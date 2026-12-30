# API Debugging Skill — Repository and GitHub Structure

## Repository identity

- **Repository:** `api-debugging-skill`
- **Skill directory name:** `api-debugging-skill`
- **Skill frontmatter name:** `api-debugging-skill`
- **Collection:** AI Developer Toolkit
- **Hosting:** Personal GitHub account
- **Visibility:** Public, after owner approval
- **Default branch:** `main`
- **License:** MIT; approved by owner 2026-12-30
- **npm package:** None planned. This is a folder-based Agent Skill.

## Recommended repository tree

```text
api-debugging-skill/
│
├── SKILL.md                         # Required: agent instructions
├── README.md                        # GitHub landing page and install guide
├── PRODUCT.md                       # Authoritative product specification
├── BUILD_PLAN.md                    # Authoritative implementation plan
├── REPO_STRUCTURE.md                # This repository guide
├── LICENSE                          # MIT License
├── .gitignore
│
├── references/                      # Load only when relevant
│   ├── debugging-workflow.md
│   ├── http-status-guide.md
│   ├── safe-testing-and-secrets.md
│   └── report-template.md
│
├── examples/                        # Worked examples; illustrative data only
│   ├── 400-validation-error.md
│   ├── 401-authentication-error.md
│   ├── 403-authorization-error.md
│   ├── 429-rate-limit.md
│   ├── 500-server-error.md
│   ├── timeout-and-upstream-error.md
│   └── response-contract-mismatch.md
│
└── evals/                           # Test prompts and expected behavior
    ├── README.md
    ├── scenarios.md
    └── scoring-rubric.md
```

## Why the Skill lives at the repository root

The Agent Skills format expects a skill directory containing `SKILL.md`. This repository's root directory is the Skill directory. Its folder name and the `name` field in `SKILL.md` must both be `api-debugging-skill`.

This keeps installation straightforward: a compatible client receives the `api-debugging-skill` folder, and the root `SKILL.md` is discovered there. Product documentation and evaluation files can remain in the same repository for maintainers and GitHub visitors.

## Relationship to AI Developer Toolkit

Keep the projects in separate repositories under the same personal GitHub account:

```text
github.com/<your-account>/
│
├── api-inspector-mcp/       # Published npm MCP package + source repository
├── api-debugging-skill/     # This repository; portable Agent Skill
└── code-review-skill/       # Future independent Agent Skill repository
```

Do not create a monorepo for these projects. Each project has its own versioning, documentation, release process and user installation path.

## Suggested GitHub metadata

**Description**

`A portable Agent Skill for safe, evidence-based diagnosis of REST API failures, with optional integration for API Inspector MCP.`

**Topics**

- `agent-skills`
- `ai-agents`
- `api-debugging`
- `rest-api`
- `developer-tools`
- `mcp`

**README links**

- API Inspector MCP: https://github.com/Smit-Bharshankar/api-inspector-mcp
- AI Developer Toolkit: link to the portfolio collection/profile section when available
- Agent Skills specification: https://agentskills.io/specification

Do not add links to the future Code Review Skill until that repository exists.

## Git conventions

- Primary branch: `main`.
- Use conventional commits, for example:
  - `docs: add API debugging skill specification`
  - `feat: add core API debugging workflow`
  - `docs: add HTTP status reference`
  - `test: add API debugging evaluation scenarios`
  - `chore: prepare skill release`
- Never force-push or rewrite published history as part of routine setup.
- Do not commit API keys, bearer tokens, cookies, personal data or private API samples.
- Keep `.env`, editor state, OS metadata and temporary files out of Git.
- Preserve `PRODUCT.md`, `BUILD_PLAN.md` and examples in the public repository; they explain the design and demonstrate the engineering work.

## Installation and distribution

This Skill is distributed as a directory, not as a Node.js service. Do not add `package.json` or publish it to npm in v1.

The README should explain how to clone/download the repository and place the `api-debugging-skill` directory in a Skills location supported by the user's agent client. Installation locations and reload/activation behavior vary by client; link to the official client documentation and only claim clients that have actually been tested.

API Inspector MCP is optional. The Skill should still provide a useful workflow when that MCP is not installed.
