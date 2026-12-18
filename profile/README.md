<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Alpine-Ronin/.github/main/profile/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/Alpine-Ronin/.github/main/profile/logo.svg" alt="Alpine Ronin" width="380">
  </picture>
</p>

<p align="center">
  <strong>PHP, beyond the usual.</strong><br>
  Open source tools and apps that take PHP where it is not expected to go.
</p>

---

PHP runs a large part of the web, yet it is rarely the first language people reach for when the problem is new.
Alpine Ronin builds where PHP is not expected: guardrails for AI coding agents, Laravel's ideas brought to Rust, and
native mobile apps with NativePHP.

## Coding with AI agents

Agents write code fast. They also run commands they should not, guess at code they have not read and walk past the
architecture a team agreed on. These tools sit between the agent and the project, and work with any agent (Claude
Code, Codex, Cursor and others).

| | |
|---|---|
| [**phpgraph**](https://github.com/Alpine-Ronin/phpgraph) | A knowledge graph of your PHP codebase, for AI coding agents. Static analysis over MCP: no LLM, no network, no embeddings, deterministic facts with a confidence level each. |
| [**Airlock**](https://github.com/Alpine-Ronin/airlock) | Every agent command passes through it. An MCP server that lets any agent run shell commands on your machine, without trusting the agent with your machine. |
| [**Kekkai**](https://github.com/Alpine-Ronin/kekkai) | Makes an AI coding agent's diff reviewable. The agent declares what it will change over MCP; edits outside that scope are refused, and the diff is reviewed and your checks run before it stops. |
| [**Hachibu**](https://github.com/Alpine-Ronin/hachibu) | Picks the reasoning effort for each task before your coding agent starts, then learns from outcomes which level was enough. Fewer tokens, same results, every decision explained. |

## Laravel, elsewhere

| | |
|---|---|
| [**bento**](https://github.com/Alpine-Ronin/laravel-bento) | Keeps a coding agent's PHP Laravel habits out of your Laravel for Rust code. Compile-tested traps, condensed rules and an MCP server that answers from the crate version your Cargo.lock pins. |

## Native mobile

Plugins and apps for iPhone and Android, written in PHP with [NativePHP](https://nativephp.com). In progress, coming
soon.

## Principles

- **Honest.** Facts and rules, not guesses. When something is inferred, it says so.
- **Local.** Your code and your data stay on your machine.
- **Small and sharp.** Each project does one thing, and is open source.

## The name

A summit crossed by a blade. *Alpine* for the climb: taking PHP to places it is not expected to reach. *Ronin* for the
independence: small, sharp projects, beholden to no single vendor.

<p align="center"><sub>Built by <a href="https://github.com/hbenabdallah">Houssem Ben Abdallah</a> · MIT licensed</sub></p>
