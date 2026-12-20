## Description: <br>
Build, secure, and optimize production MCP servers with the TypeScript SDK (spec 2025-11-25, SDK v1.29 / v2 beta). Use when building or reviewing MCP servers or tools - covering transports, tool and schema design, error handling, security and OAuth, performance, known SDK bugs, content vs structuredContent delivery, v2 migration, MCP Apps, extensions, and the Registry. <br>

This skill is ready for commercial/non-commercial use. <br>

## Publisher: <br>
[tenequm](https://clawhub.ai/user/tenequm) <br>

### License/Terms of Use: <br>
Apache 2.0 <br>


## Use Case: <br>
Developers and engineers use this skill as a decision reference when building or reviewing production MCP servers, tools, transports, schemas, authorization, migration paths, and client compatibility behavior. <br>

### Deployment Geography for Use: <br>
Global <br>

## Known Risks and Mitigations: <br>
Risk: Example commands and MCP server patterns may be unsuitable if copied directly into a real deployment, especially around npm packages, OAuth or payment credentials, localhost servers, and internet tunnels. <br>
Mitigation: Review and adapt the examples for the target project, verify package versions and credentials handling, and test network exposure decisions before deployment. <br>
Risk: The skill is a fast-moving technical reference for MCP SDK and specification behavior, so guidance can become stale as prerelease SDKs and release candidates change. <br>
Mitigation: Confirm SDK versions, specification dates, and linked upstream documentation before relying on the guidance for production changes. <br>


## Reference(s): <br>
- [Transport Patterns](references/transport-patterns.md) <br>
- [Tool Schema Guide](references/tool-schema-guide.md) <br>
- [Security and Authorization](references/security-auth.md) <br>
- [Error Handling](references/error-handling.md) <br>
- [MCP Apps](references/mcp-apps.md) <br>
- [Extensions and Registry](references/extensions-registry.md) <br>
- [V2 Migration Guide](references/v2-migration.md) <br>
- [MCP Specification](https://modelcontextprotocol.io/specification/latest) <br>
- [MCP TypeScript SDK Docs](https://ts.sdk.modelcontextprotocol.io) <br>
- [MCP TypeScript SDK v2 Docs](https://ts.sdk.modelcontextprotocol.io/v2/) <br>
- [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) <br>
- [MCP Registry](https://modelcontextprotocol.io/registry/about) <br>


## Skill Output: <br>
**Output Type(s):** [text, markdown, code, shell commands, configuration, guidance] <br>
**Output Format:** [Markdown guidance with TypeScript snippets, shell commands, tables, and reference links] <br>
**Output Parameters:** [1D] <br>
**Other Properties Related to Output:** [Documentation-only guidance; examples should be reviewed and adapted before use in production projects.] <br>

## Skill Version(s): <br>
0.8.0 (source: frontmatter, changelog, server release metadata) <br>

## Ethical Considerations: <br>
Users should evaluate whether this skill is appropriate for their environment, review any generated or modified files before relying on them, and apply their organization's safety, security, and compliance requirements before deployment. <br>
