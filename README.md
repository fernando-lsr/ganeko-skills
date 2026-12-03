<p align="center"><a href="https://www.youtube.com/@yudiganeko"><img src="docs/assets/banner.png" alt="ganeko-skills: Codex edition of the skills by Yudi Ganeko" width="100%"></a></p>

<p align="center"><img alt="Codex" src="https://img.shields.io/badge/Codex-skills-D97757?style=flat-square&labelColor=1B2632"> <img alt="Skills" src="https://img.shields.io/badge/skills-3-2F8A5B?style=flat-square&labelColor=1B2632"> <img alt="Status beta" src="https://img.shields.io/badge/status-beta-B87A12?style=flat-square&labelColor=1B2632"> <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-8A6A3F?style=flat-square&labelColor=1B2632"></a></p>

<p align="center"><a href="README.pt-BR.md">Português</a></p>

A Codex port of [YudiG12/ganeko-skills](https://github.com/YudiG12/ganeko-skills). Install all three skills or choose individual ones.

<p align="center"><img src="docs/assets/hld-light.png" alt="Codex · $lesson:lesson, $quiz:quiz, $arch-maps:arch-maps" width="720"></p>

> These skills are in **beta**.

## Skills

| Skill | Job | Try |
|---|---|---|
| **Learn** | | |
| [`lesson`](plugins/lesson/skills/lesson) | One visual HTML lesson on one concept, from the real problem to the technical name. | `$lesson:lesson what is an eval` |
| [`quiz`](plugins/quiz/skills/quiz) | A Socratic quiz on a PR, code, a doc or a concept: one graded question at a time. | `$quiz:quiz 12` |
| **Document** | | |
| [`arch-maps`](plugins/arch-maps/skills/arch-maps) | Architecture maps from a script (LLD, flow maps, HLD, README banner), rendered and checked. | `$arch-maps:arch-maps` |

Each skill's folder has its own README with usage, options and an example.

## Install

Register the marketplace in Codex once.

```sh
codex plugin marketplace add fernando-lsr/ganeko-skills
```

Install the plugins you want to use. Each command installs one skill.

```sh
codex plugin add lesson@ganeko-skills
codex plugin add quiz@ganeko-skills
codex plugin add arch-maps@ganeko-skills
```

Start a new Codex session and try a prompt from the table. PR quizzes use an authenticated GitHub CLI. Architecture maps require Python 3 and Google Chrome.

## Links

[ADRs](docs/adr) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [AGENTS.md](AGENTS.md) · MIT license.
