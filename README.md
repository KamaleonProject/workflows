# workflows
Repo con workflows reutilizables para la organización.

## Revisión inline con Alibaba Open Code Review

El workflow `.github/workflows/alibaba-opencode-review.yml` se invoca desde los repositorios consumidores mediante `workflow_call`. Usa OCR para seleccionar archivos y reglas, OpenCode con `opencode-go/gpt-6-luna` como orquestador y `opencode-go/deepseek-v4.1-flash` como agente de recopilación de contexto. Publica los hallazgos válidos como comentarios en las líneas del diff, agrupados en una revisión de GitHub con evento `COMMENT` (no aprueba ni bloquea el PR).

Ejemplo de caller en el repositorio consumidor:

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

Configura `OPENCODE_API_KEY` como secreto de Actions en cada repositorio consumidor o como secreto de organización limitado a los repos autorizados. El caller debe reenviarlo explícitamente. Al probar antes de publicar la etiqueta `v1`, puedes sustituir temporalmente `@v1` por `@main`.

El repositorio central es privado: habilita su acceso desde Settings → Actions → General → Access para los repositorios consumidores de la organización. El workflow solo corre en PRs no draft cuyo head pertenece al mismo repositorio; omite PRs de forks para no exponer la clave. Además, verifica que cada comentario apunta a una línea modificada del diff y descarta ubicaciones no válidas.
