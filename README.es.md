# Claude Mods Starter Kit

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![Claude Mods Starter Kit](guia/assets/banner-es.jpg)](https://linnoff88-dev.github.io/

> Espejo ARCKHÉ de [promptadvisers/claude-mods-starter-kit](https://github.com/promptadvisers/claude-mods-starter-kit) (licencia MIT). Todo el crÃ©dito a Prompt Advisers.

## ðŸ“– GuÃ­a de uso

GuÃ­a completa en espaÃ±ol (landing + paso a paso): **https://linnoff88-dev.github.io/

## Haz que Claude Code se sienta tuyo

**Diez mods con cÃ³digo fuente. Diez prompts completos para crear. Una guÃ­a para principiantes que te dice dÃ³nde escribir cada comando.**

Un mod es el cambio que quieres. Un plugin es el paquete que lleva ese cambio a Claude Code. Empieza con una mascota en la terminal, mira el trabajo en una lÃ­nea de tiempo, encuentra los archivos que Claude creÃ³ y dÃ©jate un punto para retomar despuÃ©s.

[Empieza aquÃ­](START-HERE.md) Â· [PDF](CLAUDE-MODS-VIEWER-GUIDE.pdf) Â· [Crea el tuyo](guides/BUILD-YOUR-OWN.md) Â· [Apagar todo](guides/DATA-AND-REMOVAL.md) *(documentos en inglÃ©s)*

## Primera victoria

Con Claude Code instalado y con sesiÃ³n iniciada, ejecuta en la terminal:

```bash
claude plugin marketplace add promptadvisers/claude-mods-starter-kit --scope user
claude plugin install terminal-pet@claude-mods-kit --scope user
```

Abre una sesiÃ³n nueva de Claude Code y escribe `/pet party`. Para ocultarla, `/pet off`.

Â¿Solo quieres probar? En la carpeta del kit, ejecuta `bash scripts/try.sh terminal-pet`. Crea una carpeta de demostraciÃ³n nueva; tu configuraciÃ³n de plugins no cambia.

## Elige el cambio

| Mod | Para quÃ© | Dentro de Claude Code |
|---|---|---|
| [Terminal Pet](guides/01-terminal-pet.md) | CompaÃ±Ã­a mientras Claude trabaja. | `/pet on` |
| [Coral Skin](guides/02-coral-skin.md) | Hace el trabajo mÃ¡s fÃ¡cil de leer. | `/skin on` |
| [Context Meter](guides/03-context-meter.md) | Muestra quÃ© tan llena estÃ¡ la conversaciÃ³n. | automÃ¡tico |
| [Repo Heatmap](guides/04-repo-heatmap.md) | Muestra quÃ© archivos toca Claude. | `/heatmap open` |
| [Flight Recorder](guides/05-flight-recorder.md) | El trabajo en una lÃ­nea de tiempo. | `/timeline open` |
| [Model Router](guides/06-model-router.md) | Modelo mÃ¡s ligero para los subagentes. | `/router on` |
| [Output Tray](guides/07-output-tray.md) | Encuentra los archivos que Claude creÃ³. | `/tray show` |
| [Changes Receipt](guides/08-changes-receipt.md) | Lista clara de lo que cambiÃ³. | `/receipt on` |
| [Session Bookmarks](guides/09-session-bookmarks.md) | Nota de "vuelve aquÃ­" para la sesiÃ³n. | `/bm save Login walkthrough` |
| [Auto Handoff](guides/10-auto-handoff.md) | Punto de partida para la prÃ³xima conversaciÃ³n. | `/autohandoff` |

## QuÃ© incluye

- **VIEWER-GUIDE.html** y **CLAUDE-MODS-VIEWER-GUIDE.pdf**: guÃ­a offline con bÃºsqueda y referencia ilustrada (en inglÃ©s).
- **prompts/**: diez especificaciones completas y editables.
- **plugins/**: cÃ³digo fuente, manifiestos y pruebas.
- **demo-project/**: un flujo de login ficticio para explorar sin usar tu trabajo.
- **scripts/**: demo temporal, instalar/desactivar/desinstalar y verificaciones.
- **templates/starter-mod/**: un mod mÃ­nimo para aprender.
- **guia/**: la guÃ­a ARCKHÉ en PT, EN y ES.

## Â¿No sabes quÃ© mod crear?

El prompt [prompts-extra/find-my-best-claude-mods.es.md](prompts-extra/find-my-best-claude-mods.es.md) hace que Claude Code te entreviste, puntÃºe los mods segÃºn cÃ³mo trabajas y te devuelva un top 3 con el primer paso. Incluye 11 prompts listos y uno que audita tus sesiones. Prompt de terceros, compartido como guÃ­a gratuita ([original en inglÃ©s](prompts-extra/find-my-best-claude-mods.md) Â· [portuguÃªs](prompts-extra/find-my-best-claude-mods.pt.md)).

## Varios a la vez, o apagar el kit

```bash
bash scripts/manage.sh install user all   # instala los diez
bash scripts/manage.sh disable user all   # desactiva los diez
```

Router cambia quÃ© modelo trabaja y Handoff escribe archivos y hace una llamada extra al modelo: elige esos con calma.

## LÃ­mites

VersiÃ³n 1.0.0, verificada con Claude Code 2.1.287 en macOS el 2 de octubre de 2026. Las pruebas unitarias simulan terminal y escritorio; no es una certificaciÃ³n de extremo a extremo. Output Tray abre/muestra archivos solo en macOS. Los costos mostrados son estimaciones. Detalles en [VERIFICATION.md](VERIFICATION.md).

## CrÃ©ditos

Proyecto comunitario de [Prompt Advisers](https://promptadvisers.com) Â· [Early AI Adopters](https://www.skool.com/earlyaidopters/about). Sin vÃ­nculo con Anthropic. CÃ³digo MIT, ver [LICENSE](LICENSE). GuÃ­a PT/EN/ES: [ARCKHÉ AI](https://ARCKHÉ AI).
