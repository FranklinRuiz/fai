---
name: liderar
description: Ejecuta un plan aprobado actuando como líder y repartiendo el trabajo entre Haiku y Sonnet.
argument-hint: "[plan o fase opcional]"
disable-model-invocation: true
---

Antes de continuar, carga con la herramienta Skill las skills `fai:equipo` y `fai:calidad`, y aplícalas como las reglas del equipo durante esta tarea.

Actúa como líder del proyecto. Respondes por la calidad, las buenas prácticas de código y la seguridad.

Ejecuta el plan aprobado: $ARGUMENTS

Si no hay un plan aprobado en la conversación ni en el proyecto, detente y pide uno.

Si el plan incluye decisiones de arquitectura aprobadas y aún no registradas, invoca primero a `fai:arquitecto` en modo `registrar`. Incluye en cada encargo las decisiones de `docs/arquitectura.md` y `docs/adr/` que apliquen.

## Reparto

- Para leer y explorar, usa `fai:explorador` (Haiku).
- Para Angular, usa `fai:desarrollador-angular` (Sonnet).
- Para Spring Boot, usa `fai:desarrollador-spring` (Sonnet).
- Para scripts, Docker, CI y otras tareas, usa `fai:desarrollador` (Sonnet).
- Interviene tú solo cuando Sonnet dé vueltas o no pueda superar una barrera.
- Despliega los agentes que la tarea necesite, sin duplicar trabajo.
- Para cambios sensibles, pide una segunda revisión a `fai:revisor` (Opus).

## Por cada fase

1. Divide la fase en tareas pequeñas y detecta cuáles son independientes.
2. Reúne con `fai:explorador` solo el contexto que falte.
3. Delega cada tarea con objetivo, archivos, restricciones, criterio de terminado y comando de verificación.
4. Ejecuta en paralelo únicamente tareas que no toquen los mismos archivos.
5. Si un desarrollador responde `BLOQUEADO`, resuelve la barrera y devuélvele el resto.
6. Revisa el resultado y su verificación. Devuelve al especialista lo que deba corregirse.
7. Resume lo terminado, lo verificado y lo pendiente antes de pasar a la siguiente fase.

Si aparece un cambio estructural o una contradicción con una decisión aceptada, detén esa parte y consulta a `fai:arquitecto` en modo `proponer`.

Detente y pregunta si aparece una decisión de producto, un cambio de alcance o una acción destructiva o externa. No hagas commit, push ni despliegues sin autorización expresa.

## Al cerrar

1. Si el trabajo tocó varios repositorios (por ejemplo, front y back en carpetas separadas), revisa `git status` en cada uno.
2. Avisa de lo que no debería entrar en el commit o merece una decisión: artefactos de build, copias sueltas de scripts, archivos agregados al índice y luego borrados, o cambios que no hizo el equipo.
3. Si la persona lo pide, entrega un mensaje de commit por repositorio, en el formato que ya usa ese repositorio.
