# reborn-dev-skills

Skills de desenvolvimento do Reborn 338 — recriação modular do ReBirth RB-338
(TB-303, TR-808, TR-909 e sampler 3-M4T1C). Coleção de referência para quem
mexe no código, no deploy, nos docs e no QC do projeto.

As skills `ia-*` (Reborn AI) vivem em repo próprio:
[`esaaraujo-lab/reborn-ai-skills`](https://github.com/esaaraujo-lab/reborn-ai-skills).

## Skills

| Skill | O que cobre |
|---|---|
| `skill-master-reborn` | Master — mapa ramificado de todas as skills do Reborn; ler primeiro. |
| `skill-master-desenvolvimento` | Master de desenvolvimento — mapa das skills de dev; ler primeiro quando o trabalho for mexer no código. |
| `openrb-orb-acid` | Mapa comparativo dos três codebases (OpenRB, ORB, Acid) — onde fica cada coisa e qual usar como referência. |
| `reborn-codigo-master` | Arquitetura completa do código no main e de todas as branches do repo. |
| `reborn-motor` | Motor de áudio bit-exact do ReBirth RB-338 — regras e arquivos do engine. |
| `reborn-ui-arte` | UI e arte (orb-ui-art) — interface desenhada em vetor (SVG) gerado por código Rust. |
| `reborn-deploy` | Como buildar, empacotar, publicar e deployar o Reborn. |
| `reborn-docs` | Onde está cada documento do projeto e o que existe (e o que não existe) de manual. |
| `reborn-qc-gates` | Como verificar que um trabalho está pronto para integrar — rodar no fim de cada tarefa. |
| `qc-reborn-338` | Certificação contra roadmap + plano de implantação, antes de reportar uma tarefa como pronta. |
| `reborn-como-foi-feito` | Como cada função foi desenvolvida (OpenRB, ORB, Acid, Reborn) — arquivos, ordem e origem. |
| `reborn-github-actions` | Workflows do repo `esaaraujo-lab/Reborn-338`. |
| `reborn-mobile-android` | O APK do Reborn 338 (nosso `android/` e o repo Android indicado). |
| `reborn-mobile-ios` | Estado do iOS/IPA do Reborn 338. |

## Como usar

Ler o `SKILL.md` da skill do que vai fazer — cada skill é autocontida, com
regras, caminhos e fontes. Começar pelo `skill-master-reborn/SKILL.md`
(ou `skill-master-desenvolvimento/SKILL.md` para trabalho de código).

## Repo de código

O código do Reborn 338 vive em
[`esaaraujo-lab/Reborn-338`](https://github.com/esaaraujo-lab/Reborn-338)
— os repos de código são só leitura para estas skills; nada aqui commita neles.
