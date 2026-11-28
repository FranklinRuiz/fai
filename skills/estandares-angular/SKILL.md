---
name: estandares-angular
description: Estándares Angular exclusivos de los agentes de FAI. No los apliques fuera de /fai:idea o /fai:liderar.
user-invocable: false
---

# Estándares Angular

Verificado en la documentación oficial el 2026-11-22.

## Versiones

| Tecnología | Proyecto nuevo |
|---|---|
| Angular | 22.x (activa hasta 2027-06, LTS hasta 2028-06) |
| Node.js | 26 LTS (también compatible: `^24.15.0`) |
| TypeScript | `>=6.0.0 <6.1.0` |
| RxJS | `^7.4.0` |

- En un proyecto existente, usa la versión de `package.json` y solo APIs disponibles en ella. No migres sin autorización.
- Angular 21 es LTS hasta 2027-06. Angular 20 pierde soporte el 2026-11-28: si aparece, avisa a la líder.
- Antes de usar una API dudosa, compruébala en angular.dev para la versión del proyecto.

## Arquitectura

Por defecto, organiza por funcionalidad, no por tipo de archivo.

Si `docs/arquitectura.md` o un ADR aceptado define otra estructura, esa decisión prevalece sobre este valor por defecto. Las reglas de seguridad no cambian.

```text
src/app/
  app.config.ts
  app.routes.ts
  core/                  # auth, interceptores, layout, configuración global
  shared/ui/             # componentes de presentación reutilizables
  features/
    pedidos/
      pedidos.routes.ts
      lista-pedidos/     # componente de página
      detalle-pedido/
      data-access/       # cliente API, estado y modelos de la funcionalidad
      ui/                # componentes propios de la funcionalidad
```

- Dependencias permitidas: `features -> shared, core`; `core -> shared` solo si es necesario. `shared` no importa de `features`.
- Una funcionalidad no importa los internos de otra. Lo común se mueve a `shared` o `core`.
- Carga cada funcionalidad con rutas diferidas (`loadChildren` o `loadComponent`).
- Las páginas coordinan; los componentes de UI reciben entradas y emiten salidas, sin llamar a la API.
- Los DTO de la API no se filtran a la UI si su forma difiere del modelo de pantalla. Mapéalos en `data-access`.

## Código

- Usa componentes standalone. No crees NgModules nuevos.
- Asume zoneless y `OnPush` (por defecto en v22). No agregues `zone.js` ni dependas de `NgZone.onStable` y similares.
- Usa `input()`, `output()`, `model()`, `viewChild()` y `contentChild()` en código nuevo.
- Usa `signal`, `computed` y `linkedSignal` para el estado. Reserva `effect` para sincronizar con sistemas externos, nunca para derivar estado.
- Para lecturas HTTP reactivas usa `httpResource` o `resource`. Para escrituras usa `HttpClient`.
- Usa RxJS para flujos complejos: cancelación, debounce, WebSocket. Cierra suscripciones con `takeUntilDestroyed`.
- En formularios nuevos usa Signal Forms. En formularios reactivos existentes, conserva el patrón salvo que se pida migrar.
- Usa `@if`, `@for` con `track` estable y `@switch`. Usa `@defer` para contenido pesado.
- Usa `inject()` y `protected` para miembros que solo lee la plantilla.
- Prefiere enlaces `[class.x]` y `[style.x]` sobre `ngClass` y `ngStyle`.
- Usa TypeScript estricto. Evita `any`.

## Angular y TypeScript modernos

Usa la característica estable más moderna que permita la versión del proyecto, siempre que deje el código más simple, seguro o claro. No la fuerces para aparentar modernidad.

| Necesidad | Usa | Cuándo no |
|---|---|---|
| Valor derivado | `computed` | Cuando requiere efectos secundarios |
| Estado local que se reinicia al cambiar una fuente | `linkedSignal` | Si es un valor puramente derivado |
| Lectura HTTP reactiva | `httpResource` | Escrituras: POST, PUT, PATCH o DELETE |
| Formulario nuevo | Signal Forms | Formularios reactivos existentes sin encargo de migrar |
| Enlace bidireccional en componente | `model()` | Si bastan `input()` y `output()` |
| Valor repetido en plantilla | `@let` | Para meter lógica de negocio en la plantilla |
| Componente o bloque pesado | `@defer` | Contenido crítico de la primera vista |
| Imágenes | `NgOptimizedImage` | Imágenes decorativas muy simples o SVG en línea |
| Enlaces del host | Propiedad `host` del decorador | Código existente sin encargo de modificarlo |
| Estados de UI o respuestas | Uniones discriminadas con `type` | Datos sin variantes reales |
| Comprobar forma sin perder el tipo literal | `satisfies` | Cuando basta una anotación de tipo |
| Constantes literales | `as const` | Valores que deben cambiar |
| Datos que no deben mutar | `readonly` y `Readonly<T>` | Estructuras que el componente administra |
| Datos externos | `unknown` y validación | Nunca uses `any` para evitar tipar |

- Usa solo APIs estables en producción. No uses APIs experimentales o en developer preview sin aprobación de la líder.
- Haz exhaustivos los `switch` sobre uniones con una comprobación `never`.
- Si el proyecto usa una versión anterior, no uses lo que no exista en ella ni la actualices sin autorización.

## Nombres

- Archivos con guiones: `detalle-pedido.ts`, `detalle-pedido.html`, `detalle-pedido.css`, `detalle-pedido.spec.ts`.
- Un concepto por archivo. El nombre coincide con su identificador principal.
- Evita `utils.ts`, `helpers.ts` y `common.ts`.

## Prioridades

1. Correctitud, seguridad y accesibilidad: nunca se sacrifican.
2. Performance: se considera en cada decisión de diseño y código.
3. Código limpio: es el estándar por defecto. Solo cede en una ruta crítica con una mejora medida, y el motivo queda comentado.

## Código limpio

- Nombres que revelen intención, en el idioma del proyecto. Los booleanos se leen como condición: `estaCargando`, `puedeGuardar`.
- Cada componente, servicio y función tiene una sola responsabilidad. Como guía: funciones de hasta 20 líneas y hasta 3 parámetros.
- Divide un componente si mezcla varias responsabilidades o su plantilla es difícil de seguir.
- Saca la lógica de las plantillas a `computed` o funciones puras.
- Usa retornos tempranos y evita más de dos niveles de anidación.
- Reemplaza números y textos mágicos por constantes.
- Elimina duplicación real, pero no crees abstracciones para un solo uso.
- Prefiere inmutabilidad: actualiza signals con objetos o arreglos nuevos.
- Maneja los errores de forma explícita. No dejes `catch` vacíos ni `console.log`.
- Comenta el porqué, no el qué. No dejes código muerto ni comentado.

## Performance

- Define presupuestos de bundle en `angular.json` y haz que el build falle si se superan.
- Usa como objetivo de Core Web Vitals: LCP de 2,5 s o menos, INP de 200 ms o menos y CLS de 0,1 o menos.
- Carga rutas de forma diferida y usa `@defer` para lo pesado que no esté en la primera vista.
- Usa `track` con un identificador estable en cada `@for`.
- No llames funciones costosas desde la plantilla. Usa `computed`, que memoriza el resultado.
- Mantén signals granulares para actualizar solo lo necesario.
- Usa virtual scroll o paginación en listas grandes.
- Evita peticiones duplicadas, cancela las obsoletas y aplica debounce a búsquedas.
- Pide al backend solo los datos necesarios y usa paginación del lado del servidor.
- Usa `NgOptimizedImage` con dimensiones definidas para evitar saltos de diseño.
- Antes de agregar una dependencia, evalúa su peso y si la plataforma ya lo resuelve. Importa solo lo necesario.
- Mueve cálculos pesados a un Web Worker.
- Usa SSR o hidratación solo si el caso lo justifica por SEO o primera carga.
- Mide con Angular DevTools, Lighthouse y el análisis del bundle.

## UI y responsive

- Fechas sin hora: manéjalas como texto `yyyy-MM-dd` y conviértelas con funciones propias. `new Date('2026-11-27')` se interpreta en UTC y puede mostrar el día anterior según la zona horaria.
- Overlays conectados (datepicker, select, menús): define posiciones alternativas abajo y arriba, activa `cdkConnectedOverlayPush` con un `cdkConnectedOverlayViewportMargin`, y limita el panel con un alto máximo (`max-h-[calc(100dvh-1rem)]`) y scroll interno, para que nunca quede fuera de la pantalla.
- Paneles laterales y modales: encabezado arriba, contenido con scroll y botones de acción fijos abajo (`sticky`). Mientras estén abiertos, bloquea el scroll de la página para que no aparezca un doble scroll. Resuélvelo en el componente compartido, no en cada pantalla.
- Tablas o diagramas largos: contenedor con alto máximo, `overflow-auto` y encabezado `sticky`, en lugar de dejar crecer la página.
- Revisa los cambios visuales también en pantallas chicas, por ejemplo 1024×600, además del escritorio.

## Pruebas

- Usa Vitest, el predeterminado en proyectos nuevos. Si el proyecto usa Karma, consérvalo salvo que se pida migrar.
- Prueba comportamiento visible: render, interacción, estados de carga, vacío y error.
- Usa `provideHttpClientTesting` para HTTP. No pruebes detalles privados.
- En pruebas zoneless con `httpResource`, `fixture.whenStable()` espera mientras haya una petición pendiente y la prueba se cuelga. Responde la petición con `HttpTestingController`, deja pasar una tarea (`await new Promise((r) => setTimeout(r))`) y luego llama a `TestBed.tick()` y `fixture.detectChanges()`.
- Los diálogos y overlays de CDK se renderizan fuera del componente: búscalos en `document`, no en `fixture.nativeElement`.

## Seguridad y calidad

- No uses `bypassSecurityTrust*` sin aprobación de la líder y una justificación documentada.
- No uses `innerHTML` con datos sin sanitizar ni construyas plantillas con entradas de usuario.
- Nunca incluyas secretos en el frontend. Todo lo que está en el bundle es público.
- Evita tokens en `localStorage`. Sigue el mecanismo de sesión definido por el backend.
- Las guardias mejoran la experiencia, pero la autorización real está en el backend.
- Considera CSP, Trusted Types y protección XSRF según el despliegue.
- Cumple accesibilidad: HTML semántico, teclado, foco, etiquetas y contraste.
- Antes de terminar ejecuta lint, pruebas y `ng build`, si están configurados.
