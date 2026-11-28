# FAI

Un equipo de agentes de desarrollo para [Claude Code](https://docs.anthropic.com/en/docs/claude-code), especializado en **Angular** y **Spring Boot**.

FAI reparte cada tarea según el modelo adecuado: Opus decide y revisa, Sonnet implementa y Haiku explora. Así reservas el modelo más potente para lo que realmente lo necesita, sin renunciar a arquitectura, seguridad, performance ni código limpio.

## Qué incluye

| Componente | Modelo | Responsabilidad |
|---|---|---|
| Líder (sesión principal) | Opus | Planifica, coordina, revisa y destraba |
| `arquitecto` | Opus | Define la arquitectura en decisiones importantes |
| `explorador` | Haiku | Lee código y documentación sin modificarlos |
| `desarrollador-angular` | Sonnet | Implementa el frontend |
| `desarrollador-spring` | Sonnet | Implementa el backend |
| `desarrollador` | Sonnet | Scripts, Docker, CI y otras tareas |
| `revisor` | Opus | Segunda revisión de cambios sensibles |
| `/fai:idea` | Comando | Convierte una idea en requisitos claros |
| `/fai:liderar` | Comando | Ejecuta un plan aprobado por fases |

## Cómo está compuesto

```mermaid
flowchart TD
    U["Tú<br/>idea, decisiones y aprobación"]

    subgraph CMD["Comandos"]
        I["/fai:idea<br/>aterriza requisitos"]
        X["/fai:liderar<br/>ejecuta el plan"]
    end

    L["Líder · Opus<br/>planifica, coordina, revisa y destraba"]
    A["arquitecto · Opus<br/>decisiones importantes"]
    E["explorador · Haiku<br/>solo lectura"]
    R["revisor · Opus<br/>cambios sensibles"]

    subgraph DEV["Desarrollo · Sonnet"]
        FE["desarrollador-angular<br/>Angular 22"]
        BE["desarrollador-spring<br/>Spring Boot 4.2 · Java 21"]
        G["desarrollador<br/>scripts, Docker y CI"]
    end

    subgraph STD["Estándares"]
        SA["estandares-angular"]
        SS["estandares-spring"]
    end

    D[("docs/arquitectura.md<br/>docs/adr/")]
    P[("Código del proyecto")]
    GR[("graphify-out/<br/>grafo opcional")]

    U --> CMD
    CMD --> L
    L -. consulta .-> A
    A -. registra lo aprobado .-> D
    L --> E
    L --> DEV
    L -. segunda revisión .-> R
    DEV -. bloqueo .-> L
    SA --> FE
    SS --> BE
    D --> DEV
    E -. lee .-> P
    L -. si existe .-> GR
    DEV --> P
    R -. verifica .-> P

    classDef persona fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    classDef opus fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef sonnet fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef haiku fill:#FAECE7,stroke:#993C1D,color:#4A1B0C
    classDef recurso fill:#F1EFE8,stroke:#888780,color:#2C2C2A
    class U,I,X persona
    class L,A,R opus
    class FE,BE,G sonnet
    class E haiku
    class SA,SS,D,P,GR recurso
```

| Color | Significado |
|---|---|
| Morado | Opus: decide y revisa |
| Verde | Sonnet: implementa |
| Coral | Haiku: explora |
| Gris | Personas, comandos, estándares y archivos |

Las líneas punteadas indican pasos que ocurren solo cuando hacen falta o relaciones de consulta.

FAI se instala una vez y queda disponible en todas tus carpetas. No copia archivos a tus proyectos: solo se crea `docs/` cuando apruebas decisiones de arquitectura.

```text
fai/
├── .claude-plugin/            # datos del plugin y del marketplace
├── agents/                    # arquitecto, explorador, desarrolladores y revisor
└── skills/
    ├── idea/                  # comando /fai:idea
    ├── liderar/               # comando /fai:liderar
    ├── equipo/                # reglas internas del equipo
    ├── calidad/               # reglas para corregir, probar y reintentar
    ├── estandares-angular/
    └── estandares-spring/
```

## Requisitos

- [Claude Code](https://code.claude.com/docs) con soporte de plugins y acceso a los modelos Opus, Sonnet y Haiku.
- Git.

## Instalación

Ejecuta estos dos comandos una sola vez, desde cualquier carpeta:

```bash
claude plugin marketplace add FranklinRuiz/fai
claude plugin install fai@fai-team
```

Reinicia Claude Code y FAI estará disponible en todos tus proyectos.

Si prefieres activarlo solo en un proyecto y compartirlo con tu equipo, ejecuta el segundo comando dentro de ese proyecto:

```bash
claude plugin install fai@fai-team --scope project
```

FAI no interfiere con tus otras tareas: sus reglas se cargan solo cuando usas `/fai:idea` o `/fai:liderar`.

## Uso

Cuéntale tu idea con `/fai:idea` y ejecútala con `/fai:liderar`.

Abre Claude Code con Opus en tu proyecto. Si tienes `front` y `back` en carpetas separadas, ábrelo en la carpeta que contiene ambas:

```bash
cd /ruta/a/tu-proyecto
claude --model opus
```

Activa el modo plan con `Shift+Tab` y describe tu idea:

```text
/fai:idea Quiero un sistema de inventario para 3 almacenes, con usuarios por rol, kardex y reportes.
```

1. Responde las preguntas, que llegan de una en una.
2. Si hay decisiones importantes, el arquitecto te recomienda la mejor opción, explica cómo se hará, qué implica y qué otros caminos existen. Tú eliges **continuar**, **ajustar** u **otro camino**.
3. Revisa y aprueba el plan.
4. Ejecútalo:

```text
/fai:liderar
```

También puedes avanzar por partes con `/fai:liderar solo la fase 1`.

```mermaid
flowchart TD
    A["/fai:idea"] --> B{¿Decisión de arquitectura?}
    B -- Sí --> C[arquitecto recomienda y explica] --> D{¿Cómo sigues?}
    D -- Ajustar u otro camino --> C
    D -- Continuar --> E[Opus arma el plan]
    B -- No --> E
    E --> F{¿Apruebas?}
    F -- No --> E
    F -- Sí --> G["/fai:liderar"]
    G --> H[Especialistas implementan]
    H --> I[Opus revisa la fase]
    I -- Corregir --> H
    I -- Siguiente fase --> H
    I -- Terminado --> J[Resultado verificado]
```

Las decisiones aprobadas se guardan en `docs/arquitectura.md` y `docs/adr/`, para que las siguientes sesiones las respeten.

## Estándares

Versiones base para proyectos nuevos, verificadas el 22 de noviembre de 2026:

| Tecnología | Versión |
|---|---|
| Angular | 22 |
| Node.js | 26 LTS |
| TypeScript | 6.0 |
| Spring Boot | 4.2 |
| Spring Framework | 7.1 |
| Java | 21 LTS |

En proyectos existentes, los agentes respetan las versiones instaladas y no migran sin tu autorización.

Cuando dos objetivos chocan, se aplica este orden:

1. Correctitud y seguridad.
2. Performance.
3. Código limpio.

Además, los desarrolladores y el revisor aplican siete reglas de calidad: corregir la causa raíz, escribir la prueba primero en bugs y reglas de negocio, mantener pruebas honestas, hacer idempotentes las operaciones con reintentos, cuestionar la premisa tras dos intentos fallidos, corregir el patrón y no solo el caso, y eliminar de punta a punta lo que deja de usarse.

Para adaptar FAI a tu equipo, haz un fork, edita estos archivos e instala el plugin desde tu repositorio:

- `skills/estandares-angular/SKILL.md`
- `skills/estandares-spring/SKILL.md`
- `skills/calidad/SKILL.md`
- `skills/equipo/SKILL.md`

## Proyectos grandes: grafo opcional

FAI funciona sin dependencias adicionales. Si tu proyecto crece y el `explorador` lee muchos archivos para entender dependencias o impacto, puedes agregar [graphify](https://github.com/Graphify-Labs/graphify), una herramienta externa que crea un grafo local del código.

```bash
pip install graphifyy
cd /ruta/a/tu-proyecto
graphify update .
```

Agrega `graphify-out/` al `.gitignore` de tu proyecto. Cuando exista el grafo, la líder lo consultará para ubicar relaciones e impacto, y `explorador` confirmará el resultado en el código. Después de cambios estructurales, actualízalo con `graphify update .`.

Claude Code te pedirá permiso para ejecutar las consultas. Para no aprobarlas cada vez, puedes autorizar solo esos comandos en `.claude/settings.local.json`:

```json
{
  "permissions": {
    "allow": [
      "Bash(graphify affected:*)",
      "Bash(graphify path:*)",
      "Bash(graphify explain:*)",
      "Bash(graphify god-nodes:*)",
      "Bash(graphify query:*)"
    ]
  }
}
```

Como guía, suele valer la pena a partir de unos 500 archivos o cuando hay muchos módulos conectados. En proyectos pequeños, las búsquedas normales son suficientes.

## Seguridad

Los agentes tienen instrucciones de no hacer commit, push ni despliegues sin autorización. Estas instrucciones **no son un control técnico**: los agentes con acceso a Bash pueden ejecutar comandos según los permisos de Claude Code. Revisa los cambios, mantén los permisos ajustados y no uses credenciales de producción en tu entorno de desarrollo.

## Actualizar

```bash
claude plugin marketplace update fai-team
claude plugin update fai@fai-team
```

Reinicia Claude Code para aplicar la nueva versión.

## Desinstalar

```bash
claude plugin uninstall fai@fai-team
claude plugin marketplace remove fai-team
```

Tu código y tu carpeta `docs/` no se modifican.

## Contribuir

Las contribuciones son bienvenidas. Lee la [guía de contribución](CONTRIBUTING.md).

## Licencia

[MIT](LICENSE)
