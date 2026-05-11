<div align="center">

# `issue-creator`

**Convierte algo que viste en un issue de GitHub bien redactado — y lo publica, después de mostrarte un preview.**

Le dices a Claude *"el calendario de la app se corta, se sale de pantalla"* y obtienes un issue como el que escribiría el mejor equipo del mundo: título preciso, problema con impacto primero, dónde mirar en el código (con `file:line` verificado, sin inventar), chequeo de duplicados, labels y asignación según las reglas del repo, y criterios de aceptación. No publica nada sin tu OK.

[![Built for Claude Code](https://img.shields.io/badge/Built%20for-Claude%20Code-D97757?style=flat-square)](https://docs.claude.com/en/docs/claude-code/overview)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)
[![Español](https://img.shields.io/badge/Idioma-Espa%C3%B1ol-red?style=flat-square)](#)

</div>

---

## El problema que resuelve

Ves algo: un bug en la app, una feature que falta, una necesidad de infra. Sabes que lo *correcto* es abrir un issue en GitHub. Pero abrir un buen issue toma tiempo — hay que describir el problema, buscar dónde está en el código, revisar si ya existe uno parecido, ponerle labels, asignarlo — así que muchas veces no lo haces, o lo abres mal y termina siendo ruido.

Las soluciones que existen son o muy básicas (convierten un brain dump en issues etiquetados y ya) o no entienden el repo. **`issue-creator` hace el trabajo completo**: lee tu codebase para ubicar dónde puede estar la falla (sin prescribirte la solución — eso lo decide quien lo tome), busca duplicados, respeta el template y los labels del repo, aplica tus reglas de triage, y te muestra el issue completo antes de publicar. El resultado *sí* es bueno — no AI slop.

```
Tú:  el campo de nacionalidad no tiene selector, es free form
     │
     ▼
  Claude:  1. detecta el repo, lee labels/templates/CLAUDE.md
           2. grep "nacionalidad" / "nationality" → encuentra el componente
           3. busca issues parecidos → ninguno
           4. clasifica: bug, frontend, normal → asigna según .github/issue-triage.yml
           5. redacta el issue (estilo del repo, en el idioma del repo)
           6. ▶ TE MUESTRA EL PREVIEW COMPLETO ◀
           7. con tu OK → gh issue create → te da la URL
```

---

## ¿Qué incluye este repo?

```
issue-creator/
├── skills/
│   └── issue-creator/
│       ├── SKILL.md                        ← la skill (workflow + decisiones)
│       └── references/
│           ├── issue-quality-playbook.md   ← cómo se escribe un issue SOTA
│           ├── triage-config-format.md      ← formato de .github/issue-triage.yml
│           └── gh-cheatsheet.md             ← comandos gh exactos que usa la skill
├── config/
│   └── claude-md-additions.md               ← snippet opcional para reforzar la activación
├── examples/
│   └── issue-triage.example.yml             ← config de triage de ejemplo, listo para copiar
└── README.md                                ← este archivo
```

No necesita ningún MCP. Solo el `gh` CLI (que ya tienes si trabajas con GitHub).

---

## Tabla de contenidos

- [Quickstart (para tu Claude)](#quickstart-para-tu-claude)
- [Instalación manual paso a paso](#instalación-manual-paso-a-paso)
- [Cómo usarlo](#cómo-usarlo)
- [Config de triage por repo (opcional)](#config-de-triage-por-repo-opcional)
- [Before / After](#before--after)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Créditos](#créditos)

---

## Quickstart (para tu Claude)

> [!TIP]
> **¿Tu Claude Code está instalando esto por ti?** Si le dijiste *"instala esta skill: josuebustosn/issue-creator"*, esto es lo que tiene que hacer — son ~4 comandos, no hace falta merge de configs ni API keys:
>
> 1. `git clone https://github.com/josuebustosn/issue-creator.git` (en cualquier carpeta temporal) — o si ya está clonado, `cd` a él.
> 2. Copiar `skills/issue-creator/` (con su carpeta `references/`) a `~/.claude/skills/`.
> 3. Verificar que el usuario tiene el `gh` CLI instalado y autenticado: `gh auth status`. Si no, decirle que corra `gh auth login`.
> 4. (Opcional) Ofrecer pegar el snippet de `config/claude-md-additions.md` al final del `~/.claude/CLAUDE.md` del usuario — refuerza la activación en flujos largos. Preguntar antes de editar el CLAUDE.md.
> 5. Decirle al usuario que reinicie Claude Code para que escanee la skill nueva. Probar con: *"crea un issue: el footer del landing se ve mal en mobile"* (o cualquier cosa real) — Claude debería invocar la skill y mostrar un preview.
>
> Eso es todo. Si el repo del usuario tiene un `.github/issue-triage.yml`, la skill lo lee sola — no hay que configurar nada extra.

---

## Instalación manual paso a paso

### Prerequisito: el `gh` CLI

La skill usa el [GitHub CLI](https://cli.github.com/) para todo (listar labels, buscar issues, crear el issue, etc.). Verifica:

```bash
gh --version          # debe imprimir la versión
gh auth status        # debe decir que estás logueado
```

Si no lo tienes: instálalo desde [cli.github.com](https://cli.github.com/) y corre `gh auth login`. Si vas a usar tableros de GitHub Projects: `gh auth refresh -s project` para darle el scope.

### 1. Clonar el repo

```bash
git clone https://github.com/josuebustosn/issue-creator.git
cd issue-creator
```

### 2. Copiar la skill a `~/.claude/skills/`

**Linux / macOS / Git Bash:**
```bash
mkdir -p ~/.claude/skills
cp -r skills/issue-creator ~/.claude/skills/
```

**PowerShell (Windows):**
```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse skills\issue-creator "$HOME\.claude\skills\"
```

> [!TIP]
> **¿Tu Claude está haciendo esto por ti?** Es una copia simple de directorio — incluye la subcarpeta `references/`, que la skill carga bajo demanda. No necesita merge de nada. Después de copiar, dile al usuario que reinicie Claude Code.

### 3. (Opcional) Reforzar la activación vía CLAUDE.md

La skill **ya se auto-activa** por los triggers de su `description`. Pero si quieres forzar más la activación en flujos largos, pega el snippet de `config/claude-md-additions.md` al final de tu `~/.claude/CLAUDE.md` (global) o del `CLAUDE.md` de un repo específico.

### 4. (Opcional, por repo) Crear el config de triage

Si quieres que la skill asigne issues con precisión en tu repo (en vez de inferir), copia `examples/issue-triage.example.yml` a `<tu-repo>/.github/issue-triage.yml` y edítalo: idioma, estilo de título, áreas → labels → owners, routing especial, defaults. El formato completo está en `skills/issue-creator/references/triage-config-format.md`. Sin este archivo la skill igual funciona — usa CODEOWNERS, la lista de colaboradores, y el historial del repo como fallback, y si no está segura deja el issue sin asignar.

### 5. Verificar

Reinicia Claude Code. Luego, en cualquier repo:

```
crea un issue: la página de checkout tarda como 6 segundos en cargar
```

Claude debería invocar `issue-creator`, explorar el repo, buscar duplicados, redactar el issue, y mostrarte un preview pidiéndote OK antes de publicar. Verás un bloque `<Skill>issue-creator` en sus tool calls.

---

## Cómo usarlo

### Activación

- Explícita: `/issue-creator <lo que viste>`, o *"crea/abre un issue para X"*, *"anótalo"*, *"trackea esto"*.
- Implícita: simplemente describe algo que debería quedar registrado. La skill se dispara aunque no digas la palabra "issue".

### Ejemplos de inputs reales

La skill está hecha para inputs cortos y en lenguaje natural — exactamente como los piensas:

| Lo que escribes | Lo que produce |
|---|---|
| *"el calendario de la app se corta, se sale de la pantalla"* | Issue tipo bug, frontend; encuentra el componente del calendario y cita `file:line`; criterios de aceptación tipo "el popover se mantiene dentro del viewport a 320px" |
| *"deberíamos tener una animación rara mientras el usuario espera, que le dé dopamina"* | Issue tipo feature/UX; describe la capacidad (no la implementación), el problema que resuelve (tiempo de espera percibido), criterios de aceptación; deja el diseño abierto |
| *"hay que implementar balanceo de carga para meter más cuentas y evitar el baneo de KIU/Sabre"* | Issue tipo infra/backend; estado actual del pool de cuentas (con pointers), estado deseado, preguntas abiertas (quién lo owna, dependencias) |
| *"el campo de nacionalidad no tiene selector, es free form"* | Issue tipo bug/frontend; ubica el campo; criterios de aceptación tipo "el campo usa un selector con la lista ISO de países" |
| *"hay que contactar a KIU otra vez a ver si ya tienen API oficial"* | Issue tipo chore/infra; sin spelunking de código (no aplica); contexto del por qué, qué desbloquearía |
| *"el campo X está roto / la página Y carga lento / hay que meter el linter Z al CI"* — y `///` los separas | Detecta que son varios items, te propone la lista, y con tu OK crea N issues |
| *"...y asígnaselo a Marcos"* | Resuelve "Marcos" contra los colaboradores del repo; si hay duda te pregunta; si no existe te avisa |

### Lo que la skill NO hace

- Crear PRs, branches, o commits.
- Editar el cuerpo de un issue que ya existe (eso es `gh issue edit` directo).
- Hacer triage / labels / asignar issues que ya existen (eso es otra tarea — y algunos repos lo automatizan).
- Implementar el fix o la feature — describe el trabajo, no lo hace.

---

## Config de triage por repo (opcional)

Un archivo `.github/issue-triage.yml` en tu repo le dice a la skill cómo querés los issues ahí: idioma, estilo de título, áreas (cómo reconocerlas → qué label → quién las owna), routing especial ("todo lo de seguridad va a X", "la lógica crítica va al tech lead"), gente que va en copia pero no se le asigna código (PM/QA), y defaults (milestone, project).

- Formato completo: [`skills/issue-creator/references/triage-config-format.md`](./skills/issue-creator/references/triage-config-format.md)
- Ejemplo listo para copiar: [`examples/issue-triage.example.yml`](./examples/issue-triage.example.yml)

**Sin el archivo** la skill usa este fallback, en orden: instrucción explícita del usuario → CODEOWNERS → colaboradores + quién trabajó esa área recientemente (`git log`) → si no está segura, deja el issue sin asignar y le pone `needs-triage` (o nada) para que un humano o un bot decida.

> [!TIP]
> Si tu repo ya tiene un bot de auto-triage (un GitHub Action que etiqueta/asigna issues nuevos), apuntá el bot **y** la skill al mismo `.github/issue-triage.yml`. Así las reglas de asignación viven en un solo lugar y cuando cambia el equipo editás un archivo.

---

## Before / After

> Le dices: *"el calendario de la app se corta, se sale de la pantalla"*

### Before — Claude sin la skill

Abre algo como esto, o ni siquiera abre un issue (te responde y se olvida):

```
Title: Calendar bug
Body:  The calendar overflows the screen. We should fix the CSS so it fits.
```

Sin saber dónde está en el código, sin chequear duplicados, sin criterios de aceptación, prescribiendo "fix the CSS" sin haber mirado nada. Brain dump.

### After — Claude con `issue-creator`

Primero te muestra un preview (no publica nada todavía):

```
Repo:       acme/web (private)
Title:      fix(frontend): el popover del calendario se sale del viewport en pantallas angostas
Labels:     bug, frontend, ready          (+ el bot de auto-triage refinará después)
Assignee:   monalisa                       (owner de "frontend" según .github/issue-triage.yml)
Milestone:  none
Project:    none

Duplicate check: sin duplicados — el más cercano es #210 (cerrado, era otro componente)
Where to look:   packages/shared/components/Calendar.tsx:88 (header de mes/año, no constriñe ancho)
                 packages/shared/components/Calendar.tsx:140 (wrapper del DayPicker)

─── Issue body ───
## Problema
El calendario (date picker de búsqueda y de fecha de nacimiento) se desborda
horizontalmente del viewport en pantallas angostas, lo que lo hace ver roto y
desincentiva su uso.

## Lo que se reportó
"El calendario de la app se corta, se sale de la pantalla."

## Lo que encontré en el código
El calendario se renderiza en `packages/shared/components/Calendar.tsx`. El
header de mes/año (`:88`) y el wrapper del DayPicker (`:140`) no tienen un
constraint de ancho relativo al contenedor — en viewports estrechos el contenido
intrínseco del DayPicker empuja más allá del borde.

## Pasos para reproducir
Repro: TBD — reportado por captura rápida. Probable: abrir la app en un viewport
< ~360px (o un iPhone SE) y abrir el calendario. Confirmar.

## Hipótesis (sin confirmar)
Probablemente falta un `max-width: 100%` / overflow handling en el contenedor del
calendario o en el header — `Calendar.tsx:88` y `:140` son los lugares a revisar.
(No es una instrucción de fix — el approach lo decide quien lo tome.)

## Criterios de aceptación
- [ ] El calendario se mantiene dentro del viewport a 320px de ancho.
- [ ] Funciona igual en el date picker de búsqueda y en el de fecha de nacimiento.
- [ ] El layout en desktop no cambia.

## Preguntas abiertas
- ¿Pasa en ambos calendarios o solo en uno?
- ¿En qué breakpoints exactos empieza a desbordarse?
──────────────────

¿Lo creo / querés editar algo / lo cancelo?
```

Con tu OK, corre `gh issue create` (escribe el body a un archivo temporal para no romper el markdown), te da la URL, y te dice que el bot de auto-triage va a correr en breve.

Diferencia: ubica el problema en el código de verdad, no inventa nada, separa "lo que se reportó" de "lo que encontré", da criterios de aceptación checkables, y no te prescribe la solución.

---

## Troubleshooting

<details>
<summary><b>Claude no detecta la skill <code>issue-creator</code></b></summary>

- Reinicia Claude Code (cerrar y abrir — así re-escanea `~/.claude/skills/`).
- Verifica que el archivo está en `~/.claude/skills/issue-creator/SKILL.md` (con la carpeta `references/` al lado).
- Verifica que el frontmatter YAML del SKILL.md no está roto (líneas `---` al inicio y fin).
- Como refuerzo, pega el snippet de `config/claude-md-additions.md` en tu `~/.claude/CLAUDE.md`.

</details>

<details>
<summary><b><code>gh: command not found</code> o <code>gh auth status</code> falla</b></summary>

La skill depende del GitHub CLI. Instálalo desde [cli.github.com](https://cli.github.com/) y corre `gh auth login`. Para tableros de Projects: `gh auth refresh -s project`.

</details>

<details>
<summary><b>La skill no asigna a nadie / asigna mal</b></summary>

Sin un `.github/issue-triage.yml` la skill infiere de CODEOWNERS y el historial — y si no está segura, deliberadamente deja el issue sin asignar (mejor sin asignar que mal asignado). Para asignación precisa: copia `examples/issue-triage.example.yml` a tu repo como `.github/issue-triage.yml` y edítalo.

Si le diste una instrucción explícita ("asígnaselo a X") y no la honró: lo más probable es que "X" no matchee exactamente un login de colaborador — la skill te lo dice en el preview y ofrece la opción más cercana.

</details>

<details>
<summary><b>El issue se publicó con el markdown roto / caracteres raros</b></summary>

La skill escribe el body a un archivo temporal y usa `gh issue create --body-file` justamente para evitar esto. Si lo ves roto, tu versión de la skill está desactualizada o alguien la modificó — re-copia `skills/issue-creator/` de este repo.

</details>

<details>
<summary><b>No quiero que pre-llene labels/assignee porque mi bot de triage los pone</b></summary>

La skill detecta si el repo tiene un workflow de auto-triage y, si lo tiene, te lo dice en el preview ("el bot refinará los labels después"). Igual te propone labels/assignee porque la skill también se usa en repos sin bot — pero en el preview podés decirle "déjale el assignee al bot" y lo crea sin asignar. O ponelo en el `.github/issue-triage.yml` con `auto_triage_bot: true`.

</details>

<details>
<summary><b>Quería que respondiera mi pregunta, no que abriera un issue</b></summary>

Si tu input era una pregunta que querías contestada ahora, decíselo — la skill está hecha para reconocer eso y *no* abrir un issue. Si igual lo intentó, una versión nueva debería manejarlo mejor; reportá el caso.

</details>

---

## FAQ

**¿En qué repos funciona?**

En cualquier repo de GitHub donde tengas acceso de push o de triage (público o privado). La skill detecta el repo del directorio actual, o podés nombrarlo: *"crea un issue en el repo `acme/api`: ..."*.

**¿Necesito algún MCP?**

No. Solo el `gh` CLI. Eso hace el onboarding trivial — copiás una carpeta y listo.

**¿Publica issues automáticamente?**

Nunca. Siempre te muestra el issue completo (título, body, labels, assignee, milestone, project, chequeo de duplicados, y dónde mirar en el código) y espera tu OK. Podés editar antes de publicar.

**¿Inventa cosas (file:line, pasos de reproducción, severidad)?**

No — esa es la regla central de la skill. Solo cita `file:line` que verificó leyendo el archivo. Si no le diste pasos de reproducción y no puede inferirlos con confianza, escribe "TBD — necesita confirmación" en vez de inventarlos. La severidad la pone conservadora. Y separa siempre "lo que se reportó" de "lo que encontré en el código".

**¿Me va a decir cómo arreglar el bug?**

No — y eso es a propósito. El issue describe *el problema* y *qué significa "done"* (criterios de aceptación). Ubica dónde puede estar la falla y, si el código lo soporta, deja una *hipótesis* claramente marcada como hipótesis. Pero el *cómo* lo decide quien tome el issue. Un issue no es un design doc.

**¿Maneja varios items a la vez?**

Sí. Si tu input tiene varios items (separados por `/`, `//`, `---`, saltos de línea, bullets), la skill te muestra la lista como la entendió, te pregunta si los creás como N issues separados (o si algunos van juntos / sobran), y con tu OK los crea todos.

**¿Y casos raros tipo "haz X y asígnaselo a Marcos"?**

Sí — extrae la directiva, resuelve "Marcos" contra los colaboradores del repo, y si hay ambigüedad o no existe, te lo dice en el preview. Lo mismo con "ponelo en el milestone v2", "en el repo foo/bar", "márcalo urgente", etc.

**¿Cuánto cost de API agrega?**

El contenido de la skill se inyecta una vez por invocación, no por tool call. Overhead típico ~3-5K tokens de system prompt cuando la skill activa, más lo que tome explorar el repo (Grep/Read) — para localizar un bug suelen ser unos pocos archivos. Las `references/` se cargan solo si hacen falta.

**¿Funciona en Windows / macOS / Linux?**

Sí, los tres. `gh` es cross-platform y la skill es markdown. El paso de copiar a `~/.claude/skills/` tiene comandos para bash y PowerShell arriba.

**¿Es como `grove-issues` / `word-vomit-brain-dump-organizer` / el `github-issue-creator` de gemini-cli?**

Comparten la idea de "input desordenado → issue", pero esos son más livianos: o convierten un brain dump en issues etiquetados en un board fijo, o usan el template del repo y ya. `issue-creator` agrega lo que falta: **lee el codebase para ubicar la falla** (con `file:line` verificado), **detecta duplicados**, **triage configurable por repo** (`.github/issue-triage.yml`), y un **preview obligatorio antes de publicar**. El objetivo es que el issue publicado sea genuinamente bueno, no relleno.

---

## Créditos

- **Inspirado en** la fricción real de "vi algo, debería ser un issue, pero abrir un buen issue toma tiempo" — y en el `github-issue-creator` del [gemini-cli](https://github.com/google-gemini/gemini-cli/blob/main/.gemini/skills/github-issue-creator/SKILL.md), de donde tomamos el truco de escribir el body a un archivo temporal con `--body-file`.
- **Estándares de redacción de issues** destilados de las guías públicas de GitHub, Atlassian, y las normas de contribución de proyectos OSS maduros (Rust, Kubernetes, VS Code).
- **GitHub CLI:** [cli.github.com](https://cli.github.com/)

## License

[MIT](./LICENSE) — úsalo, modifícalo, compártelo.

## Contributing

PRs bienvenidos. Ideas:

- Variantes por idioma del SKILL.md.
- Soporte para otros trackers (Linear, Jira) detrás de la misma interfaz.
- Un skill complementario `issue-groomer` que revise issues viejos contra el playbook de calidad.
- Más ejemplos de `.github/issue-triage.yml` por tipo de equipo (OSS, agencia, SaaS, monorepo grande).

---

<div align="center">

**¿Problemas? ¿Sugerencias?** Abre un [issue](https://github.com/josuebustosn/issue-creator/issues) — sí, usando la skill 🙂 — o manda un PR.

Si esta skill te ayudó, una ⭐ en el repo es el mejor thank you.

</div>
