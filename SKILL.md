---
name: third-party-consent
description: "Requires explicit user approval before any external action that involves a third party (email, contact form, submitting or withdrawing an entry to a directory/registry/community, posting to someone else's repo or channel, npm publish, etc.). Use BEFORE calling any non-read-only third-party endpoint, sending a message, submitting a form, or contacting an external person or service on the user's behalf. Actions inside the user's own GitHub repos/releases are exempt when the user is in full control and can undo them."
---

# Third-Party Action Consent

## 核心原则

凡是**涉及第三者**（用户以外的任何人或机构：网站运营/编辑、开源维护者、邮件列表、社区、服务商、其他人）的对外动作，尤其是**不可逆或难以撤回**的动作，必须先把内容给用户看、取得明确同意后再执行。

用户自己的 GitHub 仓库、Release、分支、本地文件与配置在用户完全掌控之下、出问题可弥补，通常无需逐次请示；但**只要事情会到达第三者那里，且用户无法单方面收回，就一定要先请示**，除非用户事先明确授权了这件事。

"用户让我去撤销/去联系/去申请" 不等于授权我自行选择一个第三方渠道并立即发送。先提出方案和内容，再等同意。

## 必须先请示的行为（除非事先有明确授权）

- 发送邮件（任何邮件客户端、SMTP、API）。
- 填写并提交网站联系表单、反馈表单、客服工单。
- 向插件目录/应用市场/包索引/社区名单提交、修改或撤回条目（如 opencode.im 的 submit / withdraw / contact）。
- 向别人的仓库提 issue、PR、评论、review，或向别人的群组、论坛、社交平台发帖、留言、私信。
- 给第三方维护者、作者、编辑或其他个人发消息。
- `npm publish` / 发布到任何第三方 registry 或商店：包一旦发布就到达了第三方，且撤回窗口有限、已下载或已缓存的内容无法收回。
- 任何会让第三方收到通知、创建不可由用户删除的记录、或改变第三方系统状态的操作（POST/PUT/PATCH/DELETE、发送消息、提交表单、发起付款等）。
- 任何无法撤回、或撤回需要对方配合的操作。

## 通常可以直接做（无需逐次请示）

- 本地读写、运行测试、构建、查看文件。
- 对用户自己名下的 GitHub 仓库进行 commit、push、建分支、改描述/topics、创建 Release、改仓库可见性等（前提是用户已授权或被要求做这件事；不要 force-push 或破坏性操作，除非明确要求）。
- 只读查询公开信息（GET 页面、读 API、搜索），不产生对外记录、不通知任何人。
- 用户已经明确指定"把这个内容发给这个人/这个入口"时，可按用户给的收件人和内容执行；若需要改变收件人、渠道或内容，重新确认。

## 请求授权的流程

1. **停下**：不要先调用接口、不要"试一下"，也不要用 `action=withdraw` 之类的探测请求去试。
2. **展示完整内容**，至少包含：
   - 接收方/目标服务（具体名称、网址、端点、邮箱或账号）；
   - 渠道（邮件 / 联系表单 / API / issue / 发布等）；
   - 将发送的完整正文与关键字段（姓名、邮箱等），不要只给摘要；
   - 预期效果，以及**是否可撤回**、撤回方式；
   - 可选替代方案（若存在）。
3. **明确询问**："是否发送/提交？" 然后等待用户明确同意（"同意"、"发吧"、"确认"等）。
4. **逐次授权**：一次同意只对当次这一条内容、这一个渠道有效；内容或对象变化需要重新确认。用户给出的"事先同意"只在其明确限定的渠道、对象、内容范围内有效。
5. 用户拒绝或要求修改时，按用户意见调整后再次确认，不得换个渠道绕过。

## 如果已经误发

- 立刻如实告知用户：发给谁、渠道、完整内容、时间、影响范围，以及是否还能撤回。
- 不要为了"补救"再擅自发送第二封对外消息（例如撤回请求的撤回请求）；先说明可选方案，得到同意后再做。

## 执行前自检

在按下发送/提交之前问自己：

- 这条请求/消息会不会到达用户以外的任何人或机构？
- 用户能否单方面撤销它？
- 用户是否事先针对**这一个**对象、**这一个**渠道、**这一份**内容明确授权过？

只要"会到达第三者"且没有明确授权，就先问用户。宁可不做，也不要擅自对外发送。
