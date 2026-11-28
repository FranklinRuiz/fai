---
name: estandares-spring
description: Estándares Spring Boot exclusivos de los agentes de FAI. No los apliques fuera de /fai:idea o /fai:liderar.
user-invocable: false
---

# Estándares Spring Boot

Verificado en la documentación oficial el 2026-11-22.

## Versiones

| Tecnología | Proyecto nuevo |
|---|---|
| Java | 21 LTS, obligatorio (`java.version=21` o toolchain 21) |
| Spring Boot | 4.2.x (soporte OSS hasta 2027-12) |
| Spring Framework | 7.1.x |
| Maven / Gradle | Maven 3.6.3+ / Gradle 8.14+ o 9.x |

- Spring Boot no ofrece una línea LTS gratuita: el soporte extendido es comercial. Mantén el proyecto en una versión con soporte OSS.
- En un proyecto existente, usa la versión del `pom.xml` o Gradle y solo APIs disponibles en ella. No migres sin autorización.
- Gestiona versiones con el BOM de Spring Boot. No fijes versiones de dependencias administradas sin motivo.
- Antes de usar una propiedad o API dudosa, compruébala en docs.spring.io para la versión del proyecto.

## Arquitectura

Por defecto, usa un monolito modular con arquitectura hexagonal dentro de cada módulo. No propongas microservicios sin una necesidad clara.

Si `docs/arquitectura.md` o un ADR aceptado define otra estructura, esa decisión prevalece sobre este valor por defecto. Las reglas de seguridad no cambian.

```text
com.empresa.app/
  Application.java
  shared/                  # solo conceptos realmente transversales
  pedidos/
    api/                   # contrato público para otros módulos
    domain/                # entidades, value objects, reglas y puertos
    application/           # casos de uso y transacciones
    infrastructure/
      web/                 # controladores y DTO HTTP
      persistence/         # JPA, repositorios y mapeos
      client/              # clientes de servicios externos
```

- Dependencias hacia adentro: `infrastructure -> application -> domain`.
- `domain` no depende de Spring, JPA, Jackson ni HTTP.
- Un módulo solo usa el paquete `api` de otro. Nunca accede a sus repositorios o tablas.
- Prefiere eventos de dominio para integrar módulos sin acoplarlos.
- Protege estos límites con pruebas de ArchUnit o Spring Modulith. Antes de agregar Modulith, confirma su compatibilidad con la versión de Boot.
- Controladores delgados: validan, llaman un caso de uso y mapean la respuesta. Nunca exponen entidades JPA.

## Código

- Usa inyección por constructor con campos `final`.
- Usa `record` para DTO, comandos, eventos y `@ConfigurationProperties`.
- Usa los starters modulares de Boot 4, por ejemplo `spring-boot-starter-webmvc` en lugar de `spring-boot-starter-web`. No uses `spring-boot-starter-classic` en código nuevo.
- Usa Jackson 3 (`tools.jackson`). No agregues el módulo puente de Jackson 2.
- Usa JSpecify (`org.jspecify.annotations`) para nulabilidad.
- Usa `RestClient` o clientes `@HttpExchange` con timeouts explícitos. No uses `RestTemplate` ni `TestRestTemplate`.
- Versiona la API con el soporte nativo de Spring Framework 7 cuando haya cambios incompatibles.
- Devuelve errores con `ProblemDetail` (RFC 9457) desde un `@RestControllerAdvice`, sin filtrar trazas ni detalles internos.
- Valida entradas con Bean Validation en el borde y aplica invariantes en el dominio.
- Considera hilos virtuales con `spring.threads.virtual.enabled=true`, limitando la concurrencia hacia recursos escasos como la base de datos.

## Java moderno

Usa la característica estable más moderna que permita la versión de Java del proyecto, siempre que deje el código más simple, seguro o claro. No la fuerces para aparentar modernidad.

| Necesidad | Usa | Cuándo no |
|---|---|---|
| Datos inmutables: DTO, comandos, eventos, value objects | `record`, con validación en el constructor compacto | Entidades JPA u objetos con estado mutable e identidad |
| Conjunto cerrado de variantes: resultados, estados, errores | `sealed interface` con `record` | Jerarquías que terceros deben extender |
| Decidir según tipo o variante | `switch` con patrones y guardas `when`, exhaustivo y sin `default` en tipos sellados | Polimorfismo simple, donde basta un método |
| Extraer campos | Record patterns e `instanceof` con patrón | Patrones anidados difíciles de leer |
| Tipo local evidente | `var` | Cuando el tipo no se deduce al leer la línea |
| SQL, JSON o texto multilínea | Text blocks | Para concatenar entradas en consultas |
| Primer o último elemento | `getFirst()`, `getLast()`, `reversed()` | Colecciones sin orden definido |
| Colecciones inmutables | `List.of`, `Map.of`, `Stream.toList()` | Cuando el consumidor debe modificarlas |
| Transformaciones de colecciones | Streams | Rutas críticas o lógica más clara con un bucle |
| Mucha concurrencia de E/S | Hilos virtuales | Trabajo intensivo de CPU |

- Usa solo características finales de Java 21. No actives `--enable-preview`.
- No uses lo que en Java 21 es preview o aún no existe: `_`, string templates, `ScopedValue`, structured concurrency, `Gatherers` ni flexible constructor bodies.
- En Java 21, un hilo virtual queda fijado a su hilo portador si bloquea dentro de `synchronized`. Para proteger E/S usa `ReentrantLock` y revisa las librerías en pruebas de carga.
- `Optional` es para retornos, no para campos, parámetros ni DTO.
- Usa `java.time` para fechas y `BigDecimal` para dinero.
- Si el proyecto usa una versión anterior de Java, no uses lo que no exista en ella ni la subas sin autorización.

## Persistencia

- Declara `@Transactional` en casos de uso, no en controladores.
- No hagas llamadas remotas dentro de una transacción.
- Configura `spring.jpa.open-in-view=false`.
- Evita N+1 con proyecciones, `@EntityGraph` o consultas específicas. Pagina las listas.
- Versiona el esquema con Flyway o Liquibase. En producción, `ddl-auto` debe ser `validate` o `none`.
- Si el proyecto no usa Flyway ni Liquibase y versiona scripts SQL a mano, escribe cada cambio como un script idempotente con fecha en el nombre (por ejemplo `AAAA-MM-DD_NNN_descripcion.sql`). Con `ddl-auto: validate`, la entidad y el script van en el mismo cambio, y avisa a la persona que debe aplicarlo antes de reiniciar.

### N+1 que no se ven a simple vista

Revisa cada endpoint nuevo o modificado contando sus consultas: deben ser fijas, sin importar cuántos registros haya. Estos casos generan una consulta por fila aunque el código parezca correcto:

| Caso | Qué pasa | Solución |
|---|---|---|
| `save()` de una entidad con clave compuesta o ID asignado | Spring Data hace `merge`: un SELECT antes de cada INSERT | Implementa `Persistable<ID>` con `isNew()` basado en un `@Transient` que se marca en `@PostLoad` y `@PostPersist` |
| `deleteAllById` o `deleteAll(entidades)` | Un SELECT y un DELETE por registro | `@Modifying` con `DELETE ... WHERE ... IN :ids` |
| Buscar o crear dentro de un bucle (`findByX(...).orElseGet(save)`) | Una consulta por elemento | Carga todos con un solo `IN`, arma un mapa en memoria y crea solo los que falten |
| Cargar hijos por cada padre de una página | Una consulta por padre | Una consulta con `IN` de los IDs de la página y agrupa en memoria |
| Listas `IN` muy grandes | El motor rechaza la consulta (SQL Server acepta hasta 2100 parámetros) | Parte los IDs en lotes, por ejemplo de 1000 |

- Activa `hibernate.jdbc.batch_size` (por ejemplo 50), `order_inserts` y `order_updates` para agrupar escrituras. Ten en cuenta que con IDs `IDENTITY` Hibernate no puede agrupar los INSERT de esa entidad.
- Para modelos de lectura que cruzan tablas, prefiere JPQL con joins entre entidades y proyecciones por interfaz en lugar de cargar entidades y navegar sus relaciones.

## Prioridades

1. Correctitud y seguridad: nunca se sacrifican.
2. Performance: se considera en cada decisión de diseño y código.
3. Código limpio: es el estándar por defecto. Solo cede en una ruta crítica con una mejora medida, y el motivo queda comentado.

## Código limpio

- Nombres que revelen intención, en el idioma del proyecto. Evita abreviaturas y `Manager`, `Helper` o `Util` genéricos.
- Cada clase y método tiene una sola responsabilidad. Como guía: métodos de hasta 20 líneas y hasta 3 parámetros; si son más, agrúpalos en un `record`.
- Usa retornos tempranos y evita más de dos niveles de anidación.
- No uses parámetros booleanos que cambien el comportamiento. Crea dos métodos o un `enum`.
- Reemplaza números y textos mágicos por constantes o configuración.
- Elimina duplicación real, pero no crees abstracciones para un solo uso.
- Prefiere inmutabilidad y funciones sin efectos ocultos.
- Devuelve colecciones vacías en lugar de `null`.
- Usa excepciones específicas. No captures `Exception` de forma genérica ni ignores errores.
- Comenta el porqué, no el qué. No dejes código muerto ni comentado.

## Performance

- Antes de una ruta crítica, define su objetivo (por ejemplo, p95 y throughput). Optimiza con mediciones, no con suposiciones.
- Trae solo los datos necesarios: proyecciones a DTO, paginación y filtros en la base de datos. Nunca cargues una tabla en memoria para filtrarla.
- Mantén las asociaciones JPA en `LAZY` y resuelve cada caso con `@EntityGraph` o una consulta específica.
- Crea índices según las consultas reales y revisa con `EXPLAIN` las consultas críticas.
- Usa keyset pagination en tablas grandes o scroll profundo.
- Usa `@Transactional(readOnly = true)` en lecturas y mantén las transacciones cortas.
- Usa batch para escrituras masivas y streaming para exportaciones grandes.
- Dimensiona el pool de conexiones con carga real y define timeouts en base de datos y clientes HTTP.
- Con hilos virtuales, limita la concurrencia hacia recursos escasos con semáforos o pools.
- Usa caché solo en lecturas frecuentes y costosas, con TTL, invalidación y métricas de aciertos.
- Evita `Stream` y creación excesiva de objetos dentro de bucles críticos si la medición muestra impacto.
- Usa logs parametrizados y no registres cuerpos completos.
- Mide con Micrometer, pruebas de carga y JMH para microbenchmarks.

## Pruebas

- Dominio y casos de uso: pruebas unitarias con JUnit 5 y AssertJ, sin levantar Spring.
- Web: pruebas de slice con `MockMvcTester`. Usa `@MockitoBean` en lugar de `@MockBean`.
- Persistencia e integración: Testcontainers con `@ServiceConnection` y la misma base de datos de producción.
- Clientes HTTP de prueba: usa `RestTestClient`.
- Prueba casos de error, autorización y transacciones, no solo el camino feliz.

## Seguridad y operación

- Define un `SecurityFilterChain` explícito con denegación por defecto.
- Aplica autorización en el servidor, incluida la propiedad de cada recurso para evitar IDOR.
- Usa consultas parametrizadas. Nunca concatenes entradas en SQL o JPQL.
- Configura CORS con orígenes explícitos. Mantén CSRF activo si usas sesión por cookies.
- Lee los secretos del entorno o de un gestor de secretos. Nunca los guardes en `application.yml` ni los registres en logs.
- Expón por Actuator solo lo necesario. No publiques `env`, `heapdump` ni `beans`.
- Usa logs estructurados con identificador de correlación y sin datos personales.
- Antes de terminar ejecuta las pruebas y la compilación del proyecto (`mvn verify` o `gradle check`).
