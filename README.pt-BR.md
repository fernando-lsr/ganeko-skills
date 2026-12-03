<p align="center"><a href="https://www.youtube.com/@yudiganeko"><img src="docs/assets/banner.png" alt="ganeko-skills: Codex edition of the skills by Yudi Ganeko" width="100%"></a></p>

<p align="center"><img alt="Codex" src="https://img.shields.io/badge/Codex-skills-D97757?style=flat-square&labelColor=1B2632"> <img alt="Skills" src="https://img.shields.io/badge/skills-3-2F8A5B?style=flat-square&labelColor=1B2632"> <img alt="Status beta" src="https://img.shields.io/badge/status-beta-B87A12?style=flat-square&labelColor=1B2632"> <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-8A6A3F?style=flat-square&labelColor=1B2632"></a></p>

<p align="center"><a href="README.md">English</a></p>

Fork de [YudiG12/ganeko-skills](https://github.com/YudiG12/ganeko-skills) com três skills para o Codex. Instale todas ou escolha as que você usa.

<p align="center"><img src="docs/assets/hld-light.png" alt="Codex · $lesson:lesson, $quiz:quiz, $arch-maps:arch-maps" width="720"></p>

> As skills estão em **beta**.

## Skills

| Skill | Trabalho | Teste |
|---|---|---|
| **Aprender** | | |
| [`lesson`](plugins/lesson/skills/lesson) | Uma aula visual em HTML sobre um conceito, do problema real até o nome técnico. | `$lesson:lesson o que é um eval` |
| [`quiz`](plugins/quiz/skills/quiz) | Um quiz socrático sobre um PR, código, um doc ou um conceito: uma pergunta com nota por vez. | `$quiz:quiz 12` |
| **Documentar** | | |
| [`arch-maps`](plugins/arch-maps/skills/arch-maps) | Mapas de arquitetura gerados por script (LLD, mapas de fluxo, HLD, banner do README), renderizados e conferidos. | `$arch-maps:arch-maps` |

A pasta de cada skill tem o próprio README com uso, opções e um exemplo.

## Instalar

Adicione o marketplace ao Codex uma vez.

```sh
codex plugin marketplace add fernando-lsr/ganeko-skills
```

Instale os plugins que quiser usar. Cada comando instala uma skill.

```sh
codex plugin add lesson@ganeko-skills
codex plugin add quiz@ganeko-skills
codex plugin add arch-maps@ganeko-skills
```

Abra uma nova sessão do Codex e experimente um dos exemplos da tabela. Para quizzes sobre PRs, autentique o `gh`. Para gerar mapas, instale Python 3 e Google Chrome.

## Links

[ADRs](docs/adr) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [AGENTS.md](AGENTS.md) · Licença MIT.
