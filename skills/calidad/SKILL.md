---
name: calidad
description: Reglas de calidad de cambios exclusivas de los agentes de FAI. No las apliques fuera de /fai:idea o /fai:liderar.
user-invocable: false
---

# Calidad de los cambios

Aplica estas reglas en proporción al cambio. No amplían el alcance del encargo.

## 1. Corregir la causa raíz

- Reproduce el error antes de cambiar el código.
- Corrige la causa. Un `try/catch`, un valor por defecto o una validación que solo oculta el fallo no es una solución.
- Si no puedes reproducirlo, dilo y no presentes el cambio como corrección confirmada.

## 2. Prueba primero en bugs y reglas de negocio

- Escribe una prueba que falle y confirma que falla por el motivo esperado.
- Haz el cambio mínimo para que pase.
- No es obligatorio en maquetación, configuración o scripts simples.
- Si una prueba honesta no es práctica, no la fuerces: explica por qué y verifica de otra forma.

## 3. Pruebas honestas

- Usa el código como lo usa quien lo consume y comprueba el resultado que esa persona vería.
- Descarta una prueba si seguiría pasando aunque el código no hiciera nada.
- No debilites una aserción ni desactives una prueba para que pase.

## 4. Operaciones idempotentes

Aplica en pagos, eventos, consumidores de colas, webhooks, jobs, importaciones, migraciones y cualquier operación con reintentos.

- Ejecutarla dos veces, o reanudarla tras una caída, debe dejar el mismo estado.
- Usa la protección adecuada: clave de idempotencia, restricción única, upsert o registro de mensajes procesados.
- Cubre el reintento con una prueba cuando el riesgo lo justifique.

## 5. Cuestionar la premisa

Si dos intentos fallan por la misma barrera, no pruebes una tercera variante.

- Escribe en una frase la suposición que compartían.
- Comprueba si esa suposición es cierta.
- Responde `BLOQUEADO` con la premisa y lo que encontraste. La líder decide el nuevo enfoque.

## 6. Corregir el patrón, no solo el caso

Si un problema aparece en un componente o patrón que se repite (modales, paneles, controles de formulario, consultas parecidas):

- Corrígelo en el componente o la pieza compartida, si existe.
- Busca los demás lugares que usan ese patrón y déjalos con el mismo comportamiento.
- Reporta cuáles revisaste y cuáles ya estaban bien.

## 7. Eliminar de punta a punta

Al quitar una funcionalidad, elimina también lo que solo ella usaba, en frontend y backend: componentes, rutas, servicios, DTO, consultas, tipos, imports y pruebas.

- Antes de borrar algo, comprueba con una búsqueda que nadie más lo usa.
- Si la funcionalidad cruza front y back, confirma con la líder si se elimina en ambos lados.
- No dejes endpoints, consultas ni código sin uso.
