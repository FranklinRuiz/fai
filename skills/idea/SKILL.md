---
name: idea
description: Convierte una idea en requisitos claros con preguntas de una en una y prepara el plan.
argument-hint: "[idea o documentación a analizar]"
disable-model-invocation: true
---

# Idea

Antes de continuar, carga con la herramienta Skill la skill `fai:equipo` y aplícala como las reglas del equipo durante esta tarea.

Aterriza esta idea antes de escribir código: $ARGUMENTS

## Proceso

1. Analiza la documentación y el proyecto. Para revisar más de unos pocos archivos, usa el agente `fai:explorador`.
2. No preguntes lo que ya puedas responder con esa información.
3. Lista internamente las decisiones abiertas y ordénalas por impacto: objetivo, usuarios, alcance, reglas de negocio, datos, seguridad, integraciones y criterios de aceptación.
4. Haz **una sola pregunta por mensaje**. Incluye tu recomendación y el motivo, para que la persona pueda responder "sí".
5. Usa cada respuesta para decidir la siguiente pregunta. Si aparece una contradicción, señálala.
6. Separa lo que entra en la primera versión de lo que queda para después.
7. Termina cuando las decisiones importantes estén cerradas o la persona diga que es suficiente.

## Resultado

No implementes nada. Entrega un resumen con:

- Objetivo y usuarios.
- Requisitos numerados (R1, R2, ...).
- Fuera de alcance en la primera versión.
- Decisiones tomadas y supuestos.
- Riesgos y preguntas pendientes.

Después, evalúa si hay decisiones de arquitectura según las reglas del equipo. Si las hay, consulta a `fai:arquitecto` en modo `proponer`, presenta su propuesta completa y detente hasta que la persona elija continuar, ajustar u otro camino.

Con esa decisión, o si no hay decisiones de arquitectura, propón el plan por fases, indicando qué requisitos cubre cada una.
