# 安全政策（SECURITY.md）

## 支持范围

仅最新正式 Release（见 [Releases](https://github.com/belightest/ErgoAgent/releases/latest)）。旧版本不提供安全更新，请升级到最新版。

## 报告漏洞

**请通过 GitHub 私密漏洞报告（Private Vulnerability Reporting）提交**：

> Repository → Security → Report a vulnerability

该渠道仅仓库维护者可见，适合提交安全问题。**请不要在公开 Issue 中提交安全漏洞。**

## 响应承诺

| 阶段 | 时限 |
|---|---|
| 确认收到 | 72 小时内 |
| 评估与分级 | 7 天内 |
| 修复与发布 | 按严重程度，高危优先 |

## 已知安全边界（重要）

ErgoAgent 是本地软件，以下边界是**已知的设计取舍**，不属于漏洞，请在使用前阅读 [THREAT_MODEL.md](docs/THREAT_MODEL.md)：

- **局域网远程连接为明文 HTTP**——访问令牌可防止陌生设备误入，但无法防御同一网络中的专业嗅探。公共网络环境请使用 `ErgoAgent.exe --local` 仅本机模式。
- **Windows 版本未做代码签名**——首次运行可能触发 SmartScreen 提示，请核对下载来源与 Release 页公布的 SHA-256 摘要。
- **本机访问免登录（v1.0.3 起）**——本机浏览器直接可用是刻意设计；若你的电脑存在其他不可信用户账户，请评估该取舍。

## 数据与隐私

见 [PRIVACY.md](docs/PRIVACY.md)。核心原则：聊天记录、任务、文件保存在本机 `data/` 与 `workspace/` 目录；除你自行配置的模型服务商外，ErgoAgent 不向任何服务器发送数据。
