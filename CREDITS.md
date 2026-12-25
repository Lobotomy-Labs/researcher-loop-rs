# Credits

This project builds upon the following upstream projects:
- [clap](https://crates.io/crates/clap) – thanks for the great crate
- [serde](https://crates.io/crates/serde) – thanks for the great crate
- [serde_json](https://crates.io/crates/serde_json) – thanks for the great crate
- [sha2](https://crates.io/crates/sha2) – thanks for the great crate
- [time](https://crates.io/crates/time) – thanks for the great crate
- [ureq](https://crates.io/crates/ureq) – thanks for the great crate
- [url](https://crates.io/crates/url) – thanks for the great crate

License: MIT OR Apache-2.0

Built by Lobotomy Labs

## Upstream projects and marks

Third-party names, marks and upstream projects this part builds on or plugs into live here. The rest of
the repository uses Lobotomy Labs names only.

- [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) — the Hermes Agent gateway,
  CLI, protocol and docs this part plugs into (the Lobotomy Labs Agent runtime). Thank you to Nous
  Research and every Hermes contributor.
- **Rust, Cargo, clippy and rustfmt** — the Rust Project Developers and contributors (rust-lang.org);
  everything here is Rust.
- [noname-tools/noname](https://github.com/noname-tools/noname) — the Lobotomy stack's README
  presentation is inspired by it; not affiliated, and no code was copied.
  manifest, install order and stack contract this part lives in.
- **Free research sources** — arXiv, OpenAlex, Semantic Scholar, Crossref, PubMed, Hugging Face, GitHub,
  Wikipedia and the BluePages free-priced catalog. Thank you to these projects for keeping public, free
  access open.

## Models and providers

- **OVHcloud AI Endpoints** — keyless chat-completions seat for query planning; the model list includes
  `gpt-oss-120b` (OpenAI's open-weight model) as a fallback behind `DeepSeek-V4.1-Flash-1017`.
- **OpenRouter** — free model seats (`google/gemma-4-26b-a4b-it:free`, `google/gemma-4-31b-it:free`)
  when `OPENROUTER_API_KEY` is set.

## AI assistance

Anthropic Claude via the Claude Code CLI (`claude -p`), OpenAI Codex CLI (`codex exec`), and DeepSeek
(`deepseek/deepseek-v4.1-flash-1214` via OpenRouter) for delegated parts, run under the Hermes Agent
profile with Hermes Powerkit. Thank you to Anthropic, OpenAI, DeepSeek and Nous Research.

## Trademarks

Claude and Claude Code are trademarks of Anthropic. OpenAI, GPT and Codex are trademarks of OpenAI.
Hermes Agent and Nous Research are marks of Nous Research. Omarchy is a mark of its author. This project
is not affiliated with, sponsored by or endorsed by any of them; the marks appear here for attribution
only.
