# tscd-p9-pathfinder

Práctica 9 de **Tecnologías de Servicios para Ciencia de Datos (TSCD)**, Grado en Ciencia e Ingeniería de Datos, ULPGC 2026-27.

Pipeline de **integración continua con GitHub Actions** sobre *pathfinder*, una pequeña librería Java que carga un grafo ponderado desde un fichero y calcula caminos mínimos con Dijkstra (JGraphT). El código base lo proporcionó el profesor; el trabajo de la práctica son los tests y el workflow de CI.

## Qué hace el código

- `FileGraphLoader`: lee un fichero con líneas `origen,destino,peso` y construye un grafo no dirigido ponderado. Ignora las líneas mal formadas.
- `GraphContainer`: devuelve el camino mínimo entre dos vértices (`shortestPathBetween`) y su peso (`pathWeightBetween`).
- Tests con JUnit 5 y Mockito en `src/test/java`.

## Pipeline de CI (`.github/workflows/ci.yml`)

| Job | Qué hace |
|---|---|
| `archetype` | Comprueba que existe `pom.xml` y extrae las coordenadas Maven como *outputs*. |
| `build` | Compila, ejecuta los tests y empaqueta con caché de dependencias. Sube el informe de JaCoCo y, solo en `master`, el JAR. Si falla algún test, sube los informes de Surefire. |
| `coverage-check` | Puerta de calidad: falla si la cobertura de líneas o de instrucciones baja del 80 %. Escribe un resumen en el *job summary*. |
| `compatibility` | Matriz de Ubuntu 22.04/24.04 y Windows 2022 × JDK 21/25. Detecta si JaCoCo no puede instrumentar alguna versión de Java. |

Se lanza con `push` y `pull_request` a `master`, y a mano con `workflow_dispatch`. Usa permisos mínimos (`contents: read`) y cancela las ejecuciones anteriores de la misma rama.

## Stack

Java 21 · Maven · JGraphT · JUnit 5 · Mockito · JaCoCo · GitHub Actions

## Ejecución en local

```bash
mvn -B test      # tests
mvn -B verify    # tests + informe de cobertura (target/site/jacoco/index.html) + umbral del 80 %
```
