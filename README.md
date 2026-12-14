# workflows

Repositorio central de workflows reutilizables para la organización.

## Revisión inline de PR con Open Code Review

El workflow `.github/workflows/alibaba-opencode-review.yml` integra la revisión delegada de Alibaba Open Code Review con OpenCode. `opencode-go/gpt-6-luna` coordina y decide qué hallazgos reportar; `opencode-go/deepseek-v4.1-flash` recopila contexto como subagente. Cada comentario se publica en una línea modificada del diff, y solo si la ubicación se valida contra el diff actual del PR.

Ninguna corrida es automática: cada commit de un PR requiere aprobación humana explícita con un comentario `/ai-review` en el PR (o un `workflow_dispatch` manual). El plan GitHub Free no permite environments con revisores obligatorios en repositorios privados, así que la aprobación se da con el comando de comentario, que solo aceptan propietarios, miembros de la organización o colaboradores.

### Uso desde un repositorio consumidor

1. Define el secreto `OPENCODE_API_KEY` en **Settings → Secrets and variables → Actions** de cada repositorio consumidor. La clave es por repositorio; este repositorio central no la usa.
2. Añade un caller como `.github/workflows/ai-review.yml` en la rama por defecto del repositorio consumidor:

```yaml
name: AI inline review

on:
  issue_comment:
    types: [created]

permissions:
  contents: read
  pull-requests: write
  statuses: write

jobs:
  review:
    if: >
      github.event.issue.pull_request != null &&
      contains(github.event.comment.body, '/ai-review') &&
      (github.event.comment.author_association == 'OWNER' ||
       github.event.comment.author_association == 'MEMBER' ||
       github.event.comment.author_association == 'COLLABORATOR')
    uses: KamaleonProject/workflows/.github/workflows/alibaba-opencode-review.yml@v1
    with:
      pr_number: ${{ github.event.issue.number }}
    secrets:
      OPENCODE_API_KEY: ${{ secrets.OPENCODE_API_KEY }}
```

3. En cada PR, comenta `/ai-review` cuando quieras revisar el commit actual. Cada push nuevo necesita un comentario nuevo; si el PR cambia mientras corre la revisión, el workflow se niega a publicar comentarios obsoletos.

Alternativa manual sin comentario: añade también el trigger `workflow_dispatch` con un input `pr_number` (tipo `number`) al mismo caller y pásalo a `with.pr_number`. El botón «Run workflow» equivale a la aprobación humana.

Para producción, fija la llamada a un tag estable o a un SHA; usa `@main` solo durante pruebas.

### Comportamiento y seguridad

- Requiere `pull-requests: write` y `statuses: write` en el caller. Con `statuses: write` el workflow crea un commit status llamado **AI review** sobre el commit head aprobado del PR (visible como check independiente en la pestaña Checks y en branch protection si se quiere): queda `pending` mientras corre y termina como `success` (con un resumen corto; el detalle completo está en el job summary del run) o `failure` si falla la revisión o la publicación. Se usa un commit status en vez de un check run de la Checks API porque los check runs creados por API desde un workflow de `issue_comment` se adhieren a la check suite de otro workflow del commit (por ejemplo Greetings); un commit status siempre aparece con su propio nombre.
- Gate humano: el workflow reutilizable rechaza cualquier evento que no sea `issue_comment` con `/ai-review` de un propietario, miembro o colaborador, o `workflow_dispatch`. Un caller mal configurado no puede ejecutar la revisión automáticamente.
- Como el caller se dispara con `issue_comment`, GitHub ejecuta la definición desde la rama por defecto del repositorio consumidor, no desde la rama del PR: un PR no puede modificar el caller ni el gate para exponer el secreto.
- Solo revisa PRs abiertos cuyo head pertenece al mismo repositorio. Los PRs de forks se rechazan para no exponer la clave; si falta el secreto, el job lo indica y no llama a los modelos.
- Publica una revisión con evento `COMMENT` y comentarios inline; no aprueba ni bloquea el PR. Limita la salida a 30 hallazgos y omite ubicaciones que no estén en líneas modificadas.
- Usa versiones fijadas de OpenCode, OCR, el plugin y GitHub Actions. Descarta la configuración/plugin local del proyecto llamador para no ejecutar plugins aportados por el PR.
- Este repositorio es público, así que cualquier repositorio consumidor puede llamar al workflow sin configuración de acceso adicional.

## Lint de workflows de GitHub Actions

`KamaleonProject/workflows/.github/workflows/lint-github-actions.yml` es un workflow reutilizable (`workflow_call`) que ejecuta [actionlint](https://github.com/rhysd/actionlint) sobre todos los archivos `.yml` y `.yaml` de nivel superior en `.github/workflows/` del repositorio llamador. El job falla si actionlint reporta errores, de modo que los errores de sintaxis, expresiones o semántica común bloquean la verificación.

### Qué comprueba

- Sintaxis YAML y esquema de workflows de GitHub Actions.
- Sintaxis y tipos de expresiones en `if:`, `${{ }}`, variables de entorno e inputs/outputs.
- Errores semánticos comunes como contextos desconocidos, valores inválidos de shell o runner, y uso incorrecto de `needs`, `matrix` y `strategy`.
- Problemas en scripts de shell cuando shellcheck está disponible en el entorno del runner.

### Qué no comprueba

- Legibilidad, nombres, preferencias de formato ni reglas de estilo subjetivas. actionlint es un linter de corrección, no un evaluador de estilo.
- Workflows fuera de `.github/workflows/` ni archivos en subdirectorios anidados.
- Si el workflow se ejecuta correctamente; solo realiza análisis estático.

### Uso

Crea un workflow llamador en el repositorio consumidor, por ejemplo `.github/workflows/lint-workflows.yml`:

```yaml
name: Lint workflows

on:
  pull_request:
    paths:
      - '.github/workflows/**'
  push:
    branches:
      - main
    paths:
      - '.github/workflows/**'

permissions:
  contents: read

jobs:
  lint:
    uses: KamaleonProject/workflows/.github/workflows/lint-github-actions.yml@v1
```

No es necesario configurar ni pasar secrets. El job invocado se ejecuta solo con `contents: read` y hace checkout del commit del repositorio llamador, no de la rama por defecto de este repositorio central. Si el repositorio llamador no tiene archivos de workflow en `.github/workflows/`, el job informa un skip intencional y termina correctamente.

### Versionado

Fija los consumidores a un tag de release estable como `@v1`, o a un SHA de commit inmutable para mayor seguridad de la cadena de suministro. Evita `@main` en consumidores de producción; queda reservado para desarrollo y para la autovalidación de este repositorio, que invoca el workflow en el mismo commit mediante `./.github/workflows/lint-github-actions.yml`.

### Acceso desde repositorios consumidores

Este repositorio es público, así que los repositorios consumidores públicos o privados pueden llamar a sus workflows reutilizables sin configurar accesos: GitHub solo permite que un repositorio público llame workflows de repositorios públicos, y con este repositorio público la restricción no aplica. El repositorio consumidor debe tener permitido el uso de actions y workflows reutilizables en **Settings → Actions → General** (la configuración por defecto lo permite).

El repositorio central solo necesita sus propios secrets si algún workflow consumidor no los pasa desde el repositorio llamador; la revisión con IA recibe `OPENCODE_API_KEY` del repositorio consumidor.

### Dependencias

El workflow reutilizable usa las acciones oficiales `actions/checkout` y `actions/setup-go` fijadas a SHAs completos de commit, e instala la herramienta upstream `actionlint` con la versión fijada `v1.7.12`. No se usa ningún wrapper de terceros.
