## 使用 Gemini App 当子代理（gemini-app-run）

需要把独立的编码、测试、排查任务交给本机 `/Applications/Gemini.app`（Task 模式）执行时：

1. **派活前确认目录已连接**：
   `gemini-app-run resolve-mount --dir <项目目录>`
   未连接时不要强行派发，提示用户先在 Gemini App「设置 → 已连接的文件夹」添加父目录，或运行 `gemini-app-run prepare-pool --dir <父目录> --count 2`。

2. **写任务书并按宿主会话绑定派发**：
   将目标、修改范围、禁止事项和验收命令写入 `/tmp/gemini-brief.md`，运行（带上当前宿主会话 ID 复用同一 Gemini App 对话，避免每轮新开会话）：
   `gemini-app-run --dir <项目目录> --brief /tmp/gemini-brief.md --session <当前对话ID> --timeout 20`
   命令返回 0 时，stdout 输出 `result.md` 绝对路径，读取该文件获取结果（如果已配置 `gemini-app` MCP，直接调用 `dispatch(dir, brief_text, session_id=<当前对话ID>)`；仅当用户明确要求开新对话时传 `reset_session=true` / `--new-session`）。

3. **查看状态与会话绑定**：
   通过 `gemini-app-run status --all` 或 `gemini-app-run sessions` 查看任务状态与绑定映射；如需跨会话显式追问某个历史 `conv_id`，可执行：
   `gemini-app-run --dir <项目目录> --conv-id <conv_id> --brief /tmp/followup.md`

4. **注意**：若任务需要联网或本机钥匙串命令，需先按 `MAIN-USE.md` 配好 `desktop-commander` MCP；否则只派纯本地项目读写与离线测试任务。
