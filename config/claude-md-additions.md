# Adiciones a CLAUDE.md (opcional)

La skill `issue-creator` **ya se auto-activa** por los triggers en su `description` (mención de "crear un issue", "abrir un issue", o cuando alguien describe algo que descubrió y que claramente debería quedar registrado). Pero en flujos largos Claude a veces se salta invocar skills. Si quieres **reforzar** la activación, pega este snippet al final de tu `CLAUDE.md`.

## ¿Dónde va?

- **Global** (`~/.claude/CLAUDE.md`): aplica a todos tus proyectos. Recomendado si reportas cosas en varios repos.
- **De proyecto** (`<repo>/CLAUDE.md`): aplica solo ese repo.

## Snippet a pegar

```markdown
## Issues: usar siempre la skill `issue-creator`

Cuando alguien (yo o un miembro del equipo) describa en lenguaje natural algo que
debería quedar registrado como issue de GitHub — un bug que vio en la app, una
feature que mencionó al pasar, una necesidad de infra, un "hay que…", o varios de
esos a la vez — **invocar la skill `issue-creator`** antes de hacer nada.

También invocarla cuando se pida explícitamente "crear/abrir un issue", "anótalo",
"trackea esto", o se escriba `/issue-creator`.

La skill: lee el repo para ubicar dónde puede estar el problema (con file:line
verificado, sin prescribir la solución), busca duplicados, aplica los labels /
template / reglas de triage del repo, y SIEMPRE muestra un preview del issue
completo antes de publicar — solo corre `gh issue create` con tu OK.

Excepción — NO usar la skill para: crear un PR; editar el cuerpo de un issue que
ya existe cuando se da el texto exacto (eso es `gh issue edit`); hacer triage de
un issue existente; o implementar el fix (la skill describe el problema, no lo
resuelve).
```

## Si tu repo tiene su propio config de triage

Si tu repo tiene un `.github/issue-triage.yml` (ver `references/triage-config-format.md` de este repo para el formato), la skill lo lee automáticamente — no necesitas nada extra en CLAUDE.md para eso. El config maneja idioma, estilo de título, áreas → labels → owners, routing especial, y defaults. Si además tienes un bot de auto-triage (un GitHub Action que etiqueta/asigna issues nuevos), apunta el bot **y** la skill al mismo `.github/issue-triage.yml` para que las reglas de asignación vivan en un solo lugar.
