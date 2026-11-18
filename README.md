# Claude Mods Starter Kit

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![Claude Mods Starter Kit](guia/assets/banner.jpg)](https://inematds.github.io/claude-mods-starter-kit/guia/)

> Espelho INEMA de [promptadvisers/claude-mods-starter-kit](https://github.com/promptadvisers/claude-mods-starter-kit) (licenÃ§a MIT). Todo o crÃ©dito Ã  Prompt Advisers.

## ðŸ“– Guia de uso

Guia completo em portuguÃªs (landing + passo a passo): **https://inematds.github.io/claude-mods-starter-kit/guia/**

## Deixe o Claude Code com a sua cara

**Dez mods com cÃ³digo-fonte. Dez prompts completos para criar. Um guia para iniciantes que diz onde digitar cada comando.**

Um mod Ã© a mudanÃ§a que vocÃª quer. Um plugin Ã© o pacote que leva essa mudanÃ§a para o Claude Code. Comece com um bichinho no terminal, veja o trabalho numa linha do tempo, ache os arquivos que o Claude criou e deixe um ponto de retomada para depois.

[Comece aqui](START-HERE.md) Â· [PDF](CLAUDE-MODS-VIEWER-GUIDE.pdf) Â· [Crie o seu](guides/BUILD-YOUR-OWN.md) Â· [Desligar tudo](guides/DATA-AND-REMOVAL.md) *(documentos em inglÃªs)*

## Primeira vitÃ³ria

Com o Claude Code instalado e logado, rode no terminal:

```bash
claude plugin marketplace add promptadvisers/claude-mods-starter-kit --scope user
claude plugin install terminal-pet@claude-mods-kit --scope user
```

Abra uma sessÃ£o nova do Claude Code e digite `/pet party`. Para esconder, `/pet off`.

Quer sÃ³ testar? Na pasta do kit, rode `bash scripts/try.sh terminal-pet`. Ele cria uma pasta de demonstraÃ§Ã£o nova; suas configuraÃ§Ãµes de plugin nÃ£o mudam.

## Escolha a mudanÃ§a

| Mod | Para quÃª | Dentro do Claude Code |
|---|---|---|
| [Terminal Pet](guides/01-terminal-pet.md) | Companhia enquanto o Claude trabalha. | `/pet on` |
| [Coral Skin](guides/02-coral-skin.md) | Deixa o trabalho mais fÃ¡cil de ler. | `/skin on` |
| [Context Meter](guides/03-context-meter.md) | Mostra o quanto a conversa estÃ¡ cheia. | automÃ¡tico |
| [Repo Heatmap](guides/04-repo-heatmap.md) | Mostra quais arquivos o Claude mexe. | `/heatmap open` |
| [Flight Recorder](guides/05-flight-recorder.md) | O trabalho numa linha do tempo. | `/timeline open` |
| [Model Router](guides/06-model-router.md) | Modelo mais leve para os subagentes. | `/router on` |
| [Output Tray](guides/07-output-tray.md) | Acha os arquivos que o Claude criou. | `/tray show` |
| [Changes Receipt](guides/08-changes-receipt.md) | Lista clara do que mudou. | `/receipt on` |
| [Session Bookmarks](guides/09-session-bookmarks.md) | Nota de "volte aqui" para a sessÃ£o. | `/bm save Login walkthrough` |
| [Auto Handoff](guides/10-auto-handoff.md) | Ponto de partida para a prÃ³xima conversa. | `/autohandoff` |

## O que tem dentro

- **VIEWER-GUIDE.html** e **CLAUDE-MODS-VIEWER-GUIDE.pdf**: guia offline com busca e referÃªncia ilustrada (em inglÃªs).
- **prompts/**: dez especificaÃ§Ãµes completas e editÃ¡veis.
- **plugins/**: cÃ³digo-fonte, manifestos e testes.
- **demo-project/**: um fluxo de login fictÃ­cio para explorar sem usar seu trabalho.
- **scripts/**: demo temporÃ¡ria, instalar/desativar/desinstalar e checagens.
- **templates/starter-mod/**: um mod mÃ­nimo para aprender.
- **guia/**: o guia INEMA em PT, EN e ES.

## NÃ£o sabe qual mod fazer?

O prompt [prompts-extra/find-my-best-claude-mods.pt.md](prompts-extra/find-my-best-claude-mods.pt.md) faz o Claude Code te entrevistar, pontuar os mods para o seu jeito de trabalhar e devolver um top 3 com o primeiro passo. Traz 11 prompts prontos e um que audita suas sessÃµes. Prompt de terceiros, divulgado como guia gratuito ([original em inglÃªs](prompts-extra/find-my-best-claude-mods.md) Â· [espaÃ±ol](prompts-extra/find-my-best-claude-mods.es.md)).

## VÃ¡rios de uma vez, ou desligar o kit

```bash
bash scripts/manage.sh install user all   # instala os dez
bash scripts/manage.sh disable user all   # desativa os dez
```

Router muda qual modelo trabalha e Handoff grava arquivos e faz uma chamada extra ao modelo: escolha esses com calma.

## Limites

VersÃ£o 1.0.0, conferida com Claude Code 2.1.287 no macOS em 2 de outubro de 2026. Testes unitÃ¡rios simulam terminal e desktop; nÃ£o Ã© certificaÃ§Ã£o de ponta a ponta. Output Tray abre/mostra arquivos sÃ³ no macOS. Custos exibidos sÃ£o estimativas. Detalhes em [VERIFICATION.md](VERIFICATION.md).

## CrÃ©ditos

Projeto comunitÃ¡rio da [Prompt Advisers](https://promptadvisers.com) Â· [Early AI Adopters](https://www.skool.com/earlyaidopters/about). Sem vÃ­nculo com a Anthropic. CÃ³digo MIT, ver [LICENSE](LICENSE). Guia PT/EN/ES: [INEMA.CLUB](https://inema.club).

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe