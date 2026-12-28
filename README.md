# TurnDeck 0.1.2.0

[English](README.en.md) · [完整许可](LICENSE) · [图稿许可](assets/brand/NOTICE.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/turndeck-readme-banner-dark.svg">
  <img src="assets/brand/turndeck-readme-banner-light.svg" alt="审校批注指回原文，光标仍在下一段" width="100%">
</picture>

TurnDeck 帮你在不同会话间交接一件工作。人读这份指南，Agent 按需读取 `session-collab`。Plus 是多会话协作方式。工作区、通信和浏览器能力分别由 Fieldcase、hrelay 和 ego lite 提供。

## 先选环境

首批限同一受信 macOS 账号下的 Codex 与 Antigravity App，组合仅供邀请试用。下列为目标版本，实测见发行说明。hrelay 0.2.0.1 的一次真实往返与新版组件自检均不算本组合验收。

**先由人核对许可，再让宿主接触材料。** TurnDeck 源码公开，适用独立的 No Claude 许可。Fieldcase 0.1.4.1 另有[完整许可](https://github.com/rainydesignstudio/fieldcase/blob/0.1.4.1/LICENSE)。两者的第 2(e) 条均优先于第 2(c) 条的工具选择例外，禁止直接或间接用 Claude Code 或 Claude 系列模型处理各自的受限内容。

发现阶段就可能读取名称和描述。先核对会扫描目录的宿主、插件、实际模型和转发路径。混用环境只在已确认隔离的宿主或项目中放置受限内容，下载和解压位置也须隔离。无法隔离就不要放入。接入条件变化时再核。

## 按需取得

| 任务 | 需要什么 |
|---|---|
| 单会话工作 | Fieldcase 工作区即可 |
| 同宿主分工 | 加 TurnDeck，优先用宿主原生能力 |
| 跨宿主交接 | 再加 hrelay |
| 共用网页 | 需要时加 ego lite |
| 具体业务 | 按项目选择其他工具（+N），沿用其版本说明和保存规则 |

复用已获准且兼容的组件，缺哪项就暂停依赖它的动作。没有同宿主通信能力时，不绕行 hrelay。仅需跨宿主传话可单独使用 hrelay。

- [Fieldcase 0.1.4.1](https://github.com/rainydesignstudio/fieldcase/releases/tag/0.1.4.1) 提供工作区。先取同版 Guide，将整份 JSON 交回原会话核验。新建或整区复制时，按核验结果取所选语种的 ZIP 和同批清单，核对 `archive_sha256` 后解包到独立目录。其他任务先只读核对。写入前须审定工作区范围并明确授权。
- 跨宿主通信请从 [hrelay 0.2.3.0](https://github.com/rainydesignstudio/hrelay/releases/tag/0.2.3.0) 取得 macOS 脚本包、SHA-256 校验单和来源 JSON。核验后按随包指南用 Python 3.10+ 预演、安装，保留解包目录。hrelay 自有部分适用 MIT，发送方另核内容许可。
- [ego lite](https://lite.ego.app/download) 浏览器从官方取得，按原厂条款和当前版本指南接入。浏览器应用不随本包分发。

## 一次安装

1. 从 TurnDeck 同版 Release 取得 `turndeck-0.1.2.0.zip` 和 `turndeck-0.1.2.0.zip.sha256`。在隔离位置比对发布页、校验单和实际文件的 SHA-256，再解压。
2. 取完整的 `session-collab/`，内含 `SKILL.md` 和 `LICENSE`。也可从同版源码的 `skills/` 取该目录。若只拿到正文，先停用并补取同版完整目录。
3. 共享范围合规时，将两件一同放到 `~/.agents/skills/session-collab/`。遇到同名文件或链接先核归属，不覆盖。检查 [Codex](https://learn.chatgpt.com/docs/build-skills) 与 [Antigravity](https://antigravity.google/docs/skills/) 实际采用的路径。Antigravity App 的 `~/.gemini/config/skills/` 可遮蔽共享目录的同名项。记录版本、位置和摘要。

在新会话中请另一会话只读核稿，核对分流和实际读取来源。列名不代表已读。仅验证发现时不发信。日常无需重装、逐轮诊断或逐笔预演。

## 仅跨宿主时启用 Link

首批限同一安装下两个既有会话使用 CLI。首次接线确认 Codex 支持 `queue`，Antigravity App 托管接收端与 CLI 同版且就绪。不依赖按名发现或指定项目建会话。DSH、MCP 仅有组件隔离验证。下文 `whoami`、`link`、`receipt` 均为 hrelay 子命令，按随包指南用 `"$H"` 调用。

**归档不会停信，仍可能唤醒模型并消耗额度。** Link 默认关闭。双方在原会话用 `whoami` 核完整地址。用户明确核准会话、工作区及双向通信后，用 `link enable` 确认这对地址一次。非交互时须经用户核准预览，才可按原参数加 `--confirm` 和预览值，禁止自动确认。执行、写入、回复及使用额度另核授权。

- `link pause` 暂停双向发信和回复，保留绑定。原授权有效才可重新确认启用。`link revoke` 使关系失效，重连须新授权。对端离线也可暂停或撤销。宿主仍可能处理已收消息，核原号，不发探信。
- 从无 Link 的版本升级或撤销关系后，旧号仅按原范围查账，不能借新关系回复。别名不启用 Link。换会话、同名重建、分叉或换安装均须另核准。原会话重启沿用关系，不保证在线。
- 接收端未就绪、Link 未生效或有变时停下，不绕道发送、不自动恢复。

## 工作交还

先确认双方有权处理同一对象和版本。获准才发送或回复，只传必要材料。共用页面先核空间 ID 和可见范围，一次一方操作，用户接管即停。停手并核清在途操作后分别确认文件写权和空间操作权的交还。保留当前草稿和光标。

两端获准验证跨宿主通信时，用脱敏内容一发一回。原收件方确认未回过才按原号回复。`accepted` 仅表示 Antigravity 已接受，`queued` 仅表示 Codex 已入队。`receipt` 查关联，取不到正文。

Codex 成功发出请求后若只剩等待，留原号和待办，正常结束本轮。在原会话核实原生正文、双方、回信号和 `reply_to`，交接另核任务和轮次。重核授权，去重接续。不轮询、不查宿主私库。结果不明先核原号，仍不明或冲突就停，不重发、不重放。迟到回信不得覆盖当前工作。故障只报现象、影响和已有编号。

## 更新、恢复与退出

先结清在途操作，保留原安装内容及恢复依据。核对新许可、版本和摘要后成对更新，失败时恢复仍获准的原版并复核来源。旧单文件安装也须核清归属，保护手工改动。退出时只移除归属明确且未改动的完整安装目录，确认宿主不再加载。其他组件和业务数据分别维护。

升级 hrelay 前结清在途，停本安装旧组件。获准重载时先确认旧端退出，再核新端版本、绑定和就绪状态。回退到无 Link 的版本会被拒绝。移除 TurnDeck 不撤销 Link，卸载 hrelay 会撤销本安装的 Link。

本包不含宿主、账号、其他组件或统一安装器。离线取得材料不保证模型可离线使用。自动触发、重启后收信、独立部署和商业效果均不作普遍保证。
