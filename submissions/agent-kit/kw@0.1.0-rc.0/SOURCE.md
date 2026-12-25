# kw 技能的来源与前置条件

- 技能名 `kw`
- 包 npm `@chovizzz/kw`,版本 `0.1.0-rc.0`
- 包文件 sha256 `befd87190151b04a6154735a3f537df9cc5b7cd9ca961024a86b463ab220810d`
- 仓库提交 `69008265`(tag `kw-v0.1.0-rc.0`)
- 许可证 MIT

## 前置

1. 装好 Node.js 22 或更高版本。
2. `npm i -g @chovizzz/kw@0.1.0-rc.0`
3. 按项目生成配置并构建后,注册本机 MCP 服务(Claude Code),`<项目名>` 换成自己的:
   `claude mcp add --scope user kw-<项目名> -- kw mcp --config ~/.kw/<项目名>/kw.yaml`
4. 完整步骤见[安装说明「接入 Claude Code」](https://github.com/chovizzz/agent-kit/blob/kw-v0.1.0-rc.0/packages/kw/docs/INSTALL.md#接入-claude-code)。
