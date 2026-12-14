# workflows

Repositorio central de workflows reutilizables para la organización.

## Revisión inline de PR con Open Code Review

El workflow `.github/workflows/alibaba-opencode-review.yml` integra la revisión delegada de Alibaba Open Code Review con OpenCode. `opencode-go/gpt-6-luna` coordina y decide qué hallazgos reportar; `opencode-go/deepseek-v4.1-flash` recopila contexto como subagente. Cada comentario se publica en una línea modificada del diff, y solo si la ubicación se valida contra el diff actual del PR.

### Uso desde un repositorio consumidor

Añade un caller como `.github/workflows/ai-review.yml`:

```yaml
name: AI inline review

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

permissions:
  contents: read
  pull-requests: write

jobs:
  review:
    uses: KamaleonProject/workflows/.github/workflows/alibaba-opencode-review.yml@v1
    secrets:
      OPENCODE_API_KEY: ${{ secrets.OPENCODE_API_KEY }}
```

Configura `OPENCODE_API_KEY` en Actions Secrets del repositorio consumidor o como secreto de organización limitado a los repos autorizados. El caller debe reenviarlo explícitamente. Para producción, fija la llamada a un tag estable o a un SHA; usa `@main` solo durante pruebas.

### Comportamiento y seguridad

- Requiere `pull-requests: write` en el caller para publicar la revisión.
- Solo revisa PRs no draft cuyo head pertenece al mismo repositorio. Los PRs de forks se omiten para no exponer la clave; si falta el secreto, el job lo indica y no llama a los modelos.
- Publica una revisión con evento `COMMENT` y comentarios inline; no aprueba ni bloquea el PR. Limita la salida a 30 hallazgos y omite ubicaciones que no estén en líneas modificadas.
- Usa versiones fijadas de OpenCode, OCR, el plugin y GitHub Actions. Descarta la configuración/plugin local del proyecto llamador para no ejecutar plugins aportados por el PR.
- El acceso al workflow central privado se configura en los dos repositorios, como se explica en «Acceso al repositorio central privado» más abajo.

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

### Acceso al repositorio central privado

Este repositorio es privado. Un administrador de la organización debe habilitar el acceso para cada repositorio consumidor:

1. En el repositorio central, ve a **Settings → Actions → General → Access** y asegura que el repositorio sea accesible para los repositorios de la organización (ajuste de acceso a repositorios privados).
2. En cada repositorio consumidor, ve a **Settings → Actions → General → Actions permissions** y permite workflows reutilizables de `KamaleonProject/workflows`.

Sin estos ajustes, la llamada `uses:` falla antes de iniciar el job de lint.

### Dependencias

El workflow reutilizable usa las acciones oficiales `actions/checkout` y `actions/setup-go` fijadas a SHAs completos de commit, e instala la herramienta upstream `actionlint` con la versión fijada `v1.7.12`. No se usa ningún wrapper de terceros.
