# skills-anthropic-documents

Create, read and edit **Word, PDF, PowerPoint and Excel** files from your coding agent: the document skills from Anthropic's public skills repository, packaged for [Brokspace](https://github.com/brokspace/brok).

> **Third-party source.** Community import from [anthropics/skills](https://github.com/anthropics/skills), not an official Brokspace skill and not affiliated
> with or endorsed by the upstream authors. The skills keep their original license: **Apache-2.0**.

This is a **skill shard**: Markdown, references and the upstream helper scripts. brok runs nothing on install, it
asks for no permissions and sends nothing.

| Skill | What it does (upstream description) | License |
|---|---|---|
| `/docx` | Use this skill whenever the user wants to create, read, edit, or manipulate Word documents (.docx files) or Word templates (.dotx files). Tr... | Apache-2.0 (`LICENSE.txt`) |
| `/pdf` | Use this skill whenever the user wants to do anything with PDF files. This includes reading or extracting text/tables from PDFs, combining o... | Apache-2.0 (`LICENSE.txt`) |
| `/pptx` | Use this skill any time a .pptx or .potx file is involved in any way — as input, output, or both. This includes: creating slide decks, pit... | Apache-2.0 (`LICENSE.txt`) |
| `/xlsx` | Use this skill any time a spreadsheet file is the primary input or output. This means any task where the user wants to: open, read, edit, or... | Apache-2.0 (`LICENSE.txt`) |

## Install

Needs brok 0.37 or newer. In your workspace:

```sh
brok shard install https://github.com/brokspace/skills-anthropic-documents
brok skill export          # makes the skills available to your coding agent
```

Some skills call tools of their own (Python, Node, a CLI); each SKILL.md says which.

## Upstream, license and credits

| | |
|---|---|
| Source | [anthropics/skills](https://github.com/anthropics/skills), path `skills/` |
| Pinned commit | [`c82f95bc9d46711013adb11f692bcd915f559ce0`](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills) |
| License | Apache-2.0, shipped unmodified: each skill folder keeps its own upstream `LICENSE.txt` (and `NOTICE.txt` where there is one); [`LICENSE`](LICENSE) at the root is a copy of the upstream Apache-2.0 text |
| Copyright | Copyright 2026 Anthropic, PBC. |
| Authors | The upstream authors and contributors of [anthropics/skills](https://github.com/anthropics/skills/graphs/contributors). All credit for the skills is theirs. |
| Notices | [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md), copied verbatim from upstream |
| Changes | Modified by Brokspace (Apache-2.0 section 4(b)): the frontmatter `description` of `skills/docx/SKILL.md`, `skills/pdf/SKILL.md`, `skills/pptx/SKILL.md`, `skills/xlsx/SKILL.md` is shortened to brok's 400-character limit, keeping its meaning and trigger words; the exact diff is [`patches/0001-shorten-skill-descriptions.patch`](patches/0001-shorten-skill-descriptions.patch). Everything else in the skill folders is a byte-for-byte copy of the pinned commit; `scripts/check.sh` fails if they drift. Brokspace adds only the packaging: `shard.json`, `UPSTREAM.json`, this README, `scripts/` and `.github/`, under the MIT license in [`LICENSE-BROKSPACE`](LICENSE-BROKSPACE). |

Names such as Anthropic, Claude, OpenAI, Codex, Google and Gemini are trademarks of their owners and are used here
only to say where the skills come from.

Left out of this shard on purpose:

- `doc-coauthoring`: no LICENSE in its folder at this commit.
- `brand-guidelines`, `academy-guide`, `discernment-nudge`: Anthropic-specific (brand, product guidance), not general skills.
- `slack-gif-creator`, `canvas-design`, `algorithmic-art`, `theme-factory`, `internal-comms`: creative and communication skills, outside the scope of this shard (`slack-gif-creator` also relates to the FFmpeg/GPL entry in the upstream third-party notices, and `canvas-design` bundles fonts that need their own review).
- The developer skills (`claude-api`, `frontend-design`, `mcp-builder`, `skill-creator`, `web-artifacts-builder`, `webapp-testing`): in [skills-anthropic-dev](https://github.com/brokspace/skills-anthropic-dev).

## Update from upstream

```sh
scripts/sync.sh                 # re-pull at the pinned commit (must change nothing)
scripts/sync.sh <new-commit-sha> # move the pin; fails if a skill lost its LICENSE or it is no longer Apache-2.0, MIT or BSD
git diff -- '*LICENSE*' '*NOTICE*'  # a person reviews every license and notice change before the pull request
scripts/check.sh
```

Then bump `version` in `shard.json`, note the new commit in `CHANGELOG.md` and open the pull request against
`staging`. The skills list lives in `UPSTREAM.json`: add a skill only after checking its folder's license at the
new commit.

## Release

A `v<version>` tag on `main` builds `skills-anthropic-documents-<version>.tar.gz` with an attestation (see
`.github/workflows/release.yml`); `hub-evidence.yml` then records the checker's result on the Shard Hub.
