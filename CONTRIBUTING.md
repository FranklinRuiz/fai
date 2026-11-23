# Guía de contribución

Gracias por ayudar a mejorar FAI.

## Antes de empezar

- Para errores, abre un issue con los pasos para reproducirlo, tu sistema operativo y tu versión de Claude Code.
- Para cambios grandes o nuevos agentes, abre primero un issue y explica qué problema resuelven.
- No incluyas secretos, datos personales ni código privado en issues, ejemplos o pull requests.

## Estructura

```text
.claude-plugin/            Datos del plugin y del marketplace
agents/                    Agentes
skills/idea/               Comando /fai:idea
skills/liderar/            Comando /fai:liderar
skills/equipo/             Reglas internas del equipo
skills/calidad/            Reglas de calidad de los cambios
skills/estandares-*/       Estándares por tecnología
```

## Reglas para los cambios

- Mantén cada agente con una responsabilidad clara y el modelo más económico que pueda hacerla bien.
- Concede a cada agente solo las herramientas que necesita.
- Respalda los cambios de versión con documentación oficial y actualiza la fecha de verificación.
- No recomiendes funciones preview o experimentales para producción.
- FAI no debe activarse fuera de `/fai:idea` y `/fai:liderar`. Evita hooks o descripciones que lo carguen en tareas ajenas.
- Sube `version` en `.claude-plugin/plugin.json` en cada publicación para que los usuarios reciban la actualización.

## Cómo probar

1. Valida el plugin:

   ```bash
   claude plugin validate . --strict
   ```

2. Ábrelo sin instalarlo desde un proyecto temporal:

   ```bash
   claude --plugin-dir /ruta/a/fai
   ```

3. Comprueba que aparezcan los agentes `fai:*` y los comandos `/fai:idea` y `/fai:liderar`.
4. Ejecuta `/fai:idea` y confirma que cargue las reglas del equipo.

## Pull requests

- Haz un cambio enfocado por pull request.
- Explica qué cambia, por qué y cómo lo probaste.
- Actualiza el README si cambia el uso.

Al contribuir, aceptas que tu aporte se publique bajo la [licencia MIT](LICENSE).
