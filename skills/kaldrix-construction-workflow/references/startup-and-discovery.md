## Startup and Discovery

1. Read the instructions from MCP `initialize`. Use `/mcp` for all domains. Check `tools/list` for this connection. The initial list has up to 11 tools, subject to access.
   - Building scripts: `inspect_project`, `search_operations`, `describe_operation`, `preview_operation`, `execute_operation`.
   - Projects and access: `get_projects` and `list_tool_profiles`.
   - Discovery and execution: `search_tools`, `read_tool`, `call_tool` and `call_external_tool`.
2. For model changes prefer the [reviewed KBS workflow](../../kaldrix-bim-authoring/references/review-building-script.md). Use `search_operations` for a project command and `describe_operation` for its syntax. Preview the complete script together and obtain approval before saving.
3. For other tasks, use `search_tools` with `{"query":"project estimates"}` to find up to five permitted tools. Use a short Polish or English phrase and optionally filter by `group`. If nothing fits, send only `{"group":"estimates"}` to list every permitted tool in that group before saying that a feature is missing.
4. Send the exact tool name to `search_tools` in the same session, for example `{"query":"list_project_estimates"}`. Read `description`, `inputSchema`, `group`, `direct`, `invokeWith`, any `internalWhen` and the annotations. Use the actual field names, types and units. Stop if the tool is unavailable.
5. For `direct:true`, call the named tool directly. Older clients can call registered tools by name using their schemas. For `direct:false`, use `invokeWith` after retrieving the schema in this session. Send the original tool name and arguments, for example to `read_tool`:
   `{"name":"list_project_estimates","arguments":{"projectId":"<resolved project UUID>"}}`.
   - `read_tool` reads internal data. `call_tool` makes internal changes. `call_external_tool` handles possible sharing or external contact. Check [data sharing and notifications](data-sharing.md) before acting.
   - If `internalWhen` is present, use `call_tool` only for the matching internal variant. An omitted field matches when `internalByDefault` is true. Otherwise use the returned `invokeWith`.
   - An agent with only `call_tool` and no `invokeWith` uses `call_tool` for indirect calls. Keep the original operation's checks.
6. Apply the original scope, module, version and confirmation rules to the named operation. Inspect current state before writing, show the exact effects and obtain the required approval. Put any required `confirm`, `expectedModelVersion` and retry key inside `arguments` for indirect calls. Never repeat a write after an error without checking the outcome. Read the smallest relevant object after saving.
7. For missing access use [diagnostics](missing-tools.md). For a focused guide use the installed skill, or look up `describe_kaldrix_mcp` as above and supply `resourceUri` from its schema. Use `kaldrix://mcp/tool-groups` or `kaldrix://mcp/service-catalog` only when needed. A guide grants no additional access.
