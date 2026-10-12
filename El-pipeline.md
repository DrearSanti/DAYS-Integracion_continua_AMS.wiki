Responsable: Santiago

Esta página explica qué hace cada bloque del archivo `.github/workflows/ci.yml` y qué papel juega el `pom.xml`.

## Visión general

Cada vez que alguien hace push o abre un Pull Request hacia main, GitHub crea una máquina virtual Ubuntu nueva y limpia, descarga el código del commit, instala Java 17 y ejecuta `mvn -B verify`. Ese comando compila, corre las pruebas y verifica que la cobertura de líneas sea de al menos 80%. Si cualquiera de esas tres cosas falla, la ejecución queda en rojo; si todo pasa, queda en verde. En ambos casos se publican el resumen de cobertura y los reportes.

La responsabilidad está repartida en tres capas:

- El build (`pom.xml` con JaCoCo) define qué es calidad suficiente.
- El YAML (`ci.yml`) define cuándo y dónde se evalúa.
- El ruleset de GitHub define qué se puede integrar a main.

## Diagrama del flujo

```mermaid
flowchart LR
    A[push o Pull Request] --> B[Runner Ubuntu limpio]
    B --> C[Checkout del código]
    C --> D[Java 17 y caché de Maven]
    D --> E[mvn -B verify]
    E --> F{Compila, pruebas y cobertura OK}
    F -->|Sí| G[Ejecución en verde]
    F -->|No| H[Ejecución en rojo]
    E --> I[Resumen de cobertura y artefacto reportes, siempre]
```

## Bloques del ci.yml

| Bloque | Qué hace | Por qué es necesario |
|---|---|---|
| `on: push, pull_request, workflow_dispatch` | Dispara el pipeline en cada push a cualquier rama, en cada Pull Request hacia main y manualmente desde la pestaña Actions. | Cada cambio se verifica apenas llega, cuando el error es más barato de corregir. El disparo manual sirvió para nuestra primera ejecución, porque el push se hizo antes de habilitar Actions en el fork. |
| `permissions: contents: read` | Limita al pipeline a leer el código del repositorio. | Mínimo privilegio: si una dependencia o una prueba trae código malicioso, no puede modificar el repositorio ni publicar nada. |
| `runs-on: ubuntu-latest` | Ejecuta el job en una máquina virtual nueva que se destruye al terminar. | Reproducibilidad: nada queda instalado de ejecuciones anteriores, así que el resultado depende solo del código del commit y no de la máquina de alguien. |
| `actions/checkout` | Descarga el código exacto del commit que disparó el pipeline. | La máquina nueva está vacía; sin este paso no hay nada que compilar. |
| `actions/setup-java` con cache de Maven | Instala Java 17 (Temurin) y guarda las dependencias de Maven entre ejecuciones. | Paridad de entornos: la misma versión de Java que usamos en local. La caché acelera el build sin cambiar su resultado. |
| `mvn -B verify` | Compila, ejecuta las pruebas, genera el reporte de JaCoCo y verifica el umbral de cobertura. `-B` es modo batch, sin interacción. | Es el mismo comando que corremos en local: si pasa en nuestra máquina, debe pasar en el pipeline, y viceversa. Si falla, el paso falla y la ejecución queda en rojo. |
| Resumen de cobertura | Lee `target/site/jacoco/jacoco.csv`, suma las líneas cubiertas y no cubiertas y escribe el porcentaje en el resumen de la ejecución. Corre con `if: always()`. | Retroalimentación rápida: se ve la cobertura sin abrir el log. Si el CSV no existe, avisa que el build falló antes de generarlo. |
| `actions/upload-artifact` con `if: always()` | Sube los reportes de Surefire y JaCoCo como el artefacto `reportes`. | Por defecto un paso no corre si uno anterior falló, y la máquina se destruye al terminar. Sin `if: always()` perderíamos los reportes justo cuando una prueba falla, que es cuando más se necesitan. |

## Ciclo de Maven en este proyecto

| Fase | Qué ocurre |
|---|---|
| initialize | JaCoCo ejecuta `prepare-agent` y prepara el agente que mide qué líneas se ejecutan. |
| compile | Compila `src/main/java`. Un error aquí da un rojo por compilación. |
| test-compile y test | Compila y ejecuta las pruebas con Surefire. Una prueba fallida da un rojo por pruebas. |
| package | Genera el `.jar`. |
| verify | JaCoCo ejecuta `report` (HTML, CSV y XML) y luego `check`. Si la cobertura baja del 80%, da un rojo por cobertura aunque todas las pruebas pasen. |

## El papel del pom.xml

- **junit-jupiter** (con `junit-bom` 6.1.3): librería para escribir las pruebas, incluidas las parametrizadas con `@CsvSource`. El BOM fija versiones compatibles entre los módulos de JUnit y el scope `test` evita que se empaquete en el `.jar`.
- **maven-surefire-plugin** (3.5.6): ejecuta las pruebas en la fase test y deja los resultados en `target/surefire-reports/`, que luego se publican como artefacto. Su versión está fija para que el build no cambie solo.
- **jacoco-maven-plugin** (0.8.15) con tres ejecuciones: `prepare-agent` instala el agente que observa las pruebas, `report` genera el reporte en la fase verify y `check` compara la cobertura con el umbral y hace fallar el build si no se cumple. La regla es BUNDLE (todo el proyecto), contador LINE, valor COVEREDRATIO.
- **Propiedad `jacoco.cobertura.minima` (0.80)**: es el único lugar donde se define el umbral. Vive en el build y no en el YAML para que `mvn verify` dé el mismo resultado en nuestra máquina, en GitHub Actions y en GitLab CI.

## Conceptos clave que usamos

- **Integración continua:** integrar los cambios al repositorio compartido con frecuencia y verificar cada integración automáticamente con build y pruebas.
- **Pipeline:** la secuencia automática de pasos que se ejecuta ante un evento como un push o un Pull Request; aquí está definida en `ci.yml`.
- **Runner:** la máquina donde corre el pipeline. En GitHub es una máquina virtual nueva y limpia para cada ejecución.
- **Quality gate (compuerta de calidad):** condición mínima que el código debe cumplir para que el pipeline pase. En este taller, todas las pruebas en verde y cobertura de líneas de al menos 80%.
- **Artefacto:** archivo que produce el pipeline y se conserva después de que el runner se destruye; aquí, el zip `reportes` con los resultados de pruebas y cobertura.
- **Rama protegida:** regla del repositorio que impide integrar cambios a main si no llegan por Pull Request y con el pipeline en verde.