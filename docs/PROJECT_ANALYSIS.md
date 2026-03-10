# wechat-access-unqclawed 项目深度分析

## 1. 项目定位

该项目是一个 OpenClaw 渠道插件，核心目标是把“微信扫码登录 + QClaw 认证体系 + AGP WebSocket 消息协议”接入 OpenClaw 运行时，实现：

- 通过微信 OAuth 二维码登录换取 `channel token`；
- 通过 WebSocket 与 AGP 网关双向通信；
- 将下行 `session.prompt` 转给 OpenClaw Agent，再把流式结果回推上行；
- 在本地保存登录态，减少重复扫码。

简单说，它是“**OpenClaw 与微信/QClaw 网关之间的桥接层**”。

---

## 2. 架构总览

### 2.1 模块分层

- `index.ts`：插件入口，注册 channel、auth、gateway、CLI、命令等。  
- `auth/*`：认证域，包括 OAuth state 获取、code 换 token、设备绑定、token 刷新、登录态持久化。  
- `websocket/*`：连接管理与协议处理，含重连/心跳/去重/消息分发。  
- `common/*`：运行时单例、事件桥接、上下文构建。  
- `http/*`：Webhook 备用链路，主要是与已有消息上下文逻辑复用。

### 2.2 核心依赖关系

1. OpenClaw 运行时调用插件 `register`。  
2. 插件将 runtime 保存为单例，供 websocket 消息处理路径使用。  
3. gateway 启动时读取 token（配置或本地状态），创建 `WechatAccessWebSocketClient`。  
4. AGP 下发 prompt 时，通过 `message-adapter` 转成内部上下文，调用 runtime 的 reply 分发。  
5. Agent 事件总线再被转发回 AGP 的 update/response。

---

## 3. 运行原理（机制）

## 3.1 认证机制

认证主要由 `QClawAPI` 发起对 `jprxGateway` 的 `data/{cmdId}/forward` 请求，统一注入头信息：

- `X-Token`（loginKey）
- `X-Guid`（设备标识）
- `X-OpenClaw-Token`（JWT，登录后）

并通过响应头 `X-New-Token` 自动续期 JWT。接口响应里若出现特定 code（如 21004）则抛出 token 过期错误，驱动上层重新登录。

## 3.2 登录态策略

token 获取优先级：

1. 配置里的 `channels.wechat-access-unqclawed.token`
2. 本地持久化状态（默认 `~/.openclaw/wechat-access-auth.json`）
3. 都没有则提示用户执行登录

同时 gateway 启动时会尝试用 JWT 调 4058 刷新 channel token，最大 3 次，失败后回退旧 token。

## 3.3 WebSocket 通信机制

`WechatAccessWebSocketClient` 实现了：

- 连接 URL 注入 query（`token/guid/user_id`）
- 指数退避重连（上限 25s）
- ping/pong 心跳与“假死检测”
- 系统休眠唤醒检测
- 基于 `msg_id` 的重复消息去重

这是一个相对完整的“生产可用连接管理器”实现。

## 3.4 消息处理机制

下行 `session.prompt` → 处理链路：

1. 注册 active turn（支持 cancel）
2. 构建 OpenClaw 消息上下文
3. 记录 session/activity 元数据
4. 订阅 Agent 事件总线
5. 调用 reply dispatcher
6. 将 assistant/tool 流式事件映射成 AGP `session.update`
7. 最终发送 `session.promptResponse`

这套机制实现了“协议层与业务层解耦”：AGP 只做 transport，Agent 行为复用 OpenClaw 原能力。

---

## 4. 运行过程（时序）

## 4.1 首次启动到可用

1. 用户安装并启用插件。  
2. 执行 `openclaw channels login --channel wechat-access-unqclawed`。  
3. 插件拉取 state、生成微信登录 URL，并在终端输出二维码。  
4. 用户扫码后，将浏览器回跳 URL（或 code）写入临时文件。  
5. 插件轮询文件并提取 code，调用 `wxLogin` 换取 `jwtToken/channelToken`。  
6. 尝试创建 API Key、执行设备绑定。  
7. 把 token 写回 openclaw 配置并备份到独立状态文件。  
8. 重启 gateway 后，WebSocket 建连并进入收发消息状态。

## 4.2 正常会话

1. 网关下发 `session.prompt`。  
2. 插件把内容适配成内部消息，并调用 Agent。  
3. Agent 流式输出被转成 AGP `session.update`。  
4. 完成后发送 `session.promptResponse`。  
5. 如收到 cancel，则停止对应 turn 的后续推送。

---

## 5. 当前存在的问题（按优先级）

## P0/P1（高优先）

1. **登录流程存在“双轨实现”，维护成本偏高**  
   `auth.login`、`gateway.loginWithQrStart/loginWithQrWait`、CLI `/wechat login` 都涉及登录编排，字段处理和异常路径有重复，后续协议变更时容易漏改。

2. **敏感信息日志暴露风险**  
   目前多处日志会输出 token 前缀、userId、部分 payload。线上排障有用，但在共享日志环境里仍有信息泄露面。

3. **消息去重缓存仅依赖定时清理与容量控制，缺少 TTL 语义**  
   现有 Set 去重能防重复，但在极端高吞吐或长连接场景中，误判/内存占用策略仍可进一步精细化（如 LRU + TTL）。

4. **全局 pendingQrLogin 仅支持单并发二维码登录**  
   如果未来启用多账号并行登录，当前全局单对象会发生覆盖竞争。

## P2（中优先）

5. **配置结构存在“顶层 token + accounts”混用倾向**  
   `resolveAccount` 已支持 accounts，但主要 token 读取逻辑仍偏单账号路径，扩展多租户时需要统一配置模型。

6. **错误分类较粗**  
   当前大量报错以 message 文本返回，建议引入结构化错误码（网络/鉴权/协议/业务）以提升可观测性和自动恢复能力。

7. **自动化测试覆盖不足**  
   目前仓库没有成体系的单元测试/集成测试脚本，长期演进风险较高。

---

## 6. 扩展与升级方向

## 6.1 架构重构方向

1. **登录流程统一编排器（Auth Orchestrator）**  
   将 CLI 登录、gateway QR 登录、命令登录收敛到一套状态机（start / wait / finalize / bind / persist），避免重复逻辑。

2. **会话与连接管理多账号化**  
   把 `pendingQrLogin`、ws client map、token 刷新上下文都按 `accountId` 分区，形成真正的多账号并发能力。

3. **配置模型标准化**  
   推荐改为：`channels.wechat-access-unqclawed.accounts.{id}.{token,wsUrl,guid,userId}`，并保留 default 兼容迁移脚本。

## 6.2 可靠性方向

4. **引入结构化观测**  
   对关键阶段打点：登录成功率、token 刷新成功率、WS 重连次数、prompt 处理时延、cancel 生效时延。

5. **增强断线恢复策略**  
   目前已有指数退避，可继续加入抖动（jitter）和网络状态感知，避免集群级同频重连。

6. **幂等增强**  
   除了 `msg_id` 去重，可考虑服务端 ACK 或本地持久化去重窗口，以防进程重启后重复消费。

## 6.3 安全合规方向

7. **日志脱敏规范化**  
   默认日志只保留 hash/后 4 位，debug 模式才输出前缀，并设置过期保留策略。

8. **状态文件加密（可选）**  
   当前 0600 权限已做第一层防护，可考虑系统 keychain / KMS 的透明加密存储。

## 6.4 工程化方向

9. **测试体系**  
   - 单测：`QClawAPI` 响应解析、token 刷新、adapter 映射；
   - 集成：mock AGP server 验证 prompt/update/response 全链路；
   - 回归：二维码登录状态机、异常网络场景。

10. **协议版本化**  
    为 AGP envelope 增加 `version` 或 capability 协商，降低服务端协议升级带来的破坏性。

---

## 7. 结论

这个项目已经具备较完整的“可运行生产链路”：登录、持久化、token 刷新、WS 重连、流式消息映射都已打通。  
下一阶段的重点不再是“能不能跑”，而是“**能否规模化稳定运行并低成本演进**”：

- 统一认证编排（降低维护成本）
- 多账号并发能力（提升可扩展性）
- 测试与观测补齐（提高稳定性）
- 安全与配置治理（降低运营风险）

若按优先级推进，建议先做：**登录流程收敛 + 结构化错误/日志 + 核心回归测试**。
