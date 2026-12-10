# CLAUDE.md

ForgeCouncil turns a vague idea into working code: agents plan, the user picks, a coder writes it, targeted
reviewers check it, the user ships. **Not** a debate club. A tool that writes code.

## Design rules

1. **Human authority**: no score, agent or threshold blocks the user. The system informs, the user decides. The user can force ship at any point.
2. **Schema-only output**: all agent output is Zod-validated structured data plus code files. No prose outside the schema. Keep schemas within their token limits (review: max 10 issues).
3. **Explore before output**: agents use tools to read the codebase before producing output (`generateText` with tools plus a submit tool for the structured result).
4. **2/3 consensus**: planning Pass 2 changes need 2 of 3 agents to agree. Contested items go to the user.
5. **Tool permissions**: Ford has ADMIN; Carmack, Whittaker, Tesla and Knuth have READ_WRITE; everyone else READ_ONLY. A new tool (`createTool` from `@mastra/core/tools`) is registered in the tool registry with a permission level.

## Gotchas

- AI SDK v6: `LanguageModel` type (union), `inputSchema:` (not `parameters:`), `stopWhen: stepCountIs(n)` (not `maxSteps`), `tc.input` (not `tc.args`), `maxOutputTokens` (not `maxTokens`).
- OpenAI strict schema: every property must be `required`. Use `.nullable().default(null)` instead of `.optional()`.
- Mastra Agent `generate()` with structured output: `{ structuredOutput: { schema } }` returns `.object`.
- Citty runs subcommands alongside the parent `run` handler. Guard with a `rawArgs` check.
- Security: chmod 0o600 on config and session files, 0o700 on dirs; the server is localhost-only.
