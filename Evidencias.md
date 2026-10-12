Cada evidencia lleva captura de pantalla, enlace a la ejecución en la pestaña Actions y una explicación breve de lo que muestra el log. La rúbrica pide logs explicados, no solo capturas.

## 1. Primer pipeline en verde
- Enlace a la ejecución: https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/actions/runs/38059382013

Captura de la ejecución completa en verde:
<img width="1433" height="157" alt="01-ejecucion-verde" src="https://github.com/user-attachments/assets/944e88d7-026b-4835-8ae4-da59d6c8ef6c" />

(arrastrar aquí 01-ejecucion-verde.png)

Captura del resumen con el porcentaje de cobertura:

(arrastrar aquí 02-resumen-cobertura.png)

Captura del artefacto reportes publicado:

(arrastrar aquí 03-artefactos.png)

Log del paso "Compilar, probar y verificar cobertura":

(arrastrar aquí 04-log-pruebas.png)

Reporte de JaCoCo descargado del artefacto:

(arrastrar aquí 05-reporte-jacoco.png)

Explicación: el push del commit se hizo antes de habilitar Actions en el fork, y GitHub no ejecuta los pushes recibidos mientras los workflows están deshabilitados. Después de habilitarlos, lanzamos la ejecución manualmente con `workflow_dispatch` sobre el mismo commit. El job "Build, pruebas y cobertura" tardó 21 s y la ejecución completa 28 s. Corrieron el checkout, la instalación de Java 17 con caché de Maven y `mvn -B verify`, que ejecutó 11 pruebas sin fallos (`Tests run: 11, Failures: 0, Errors: 0, Skipped: 0`). JaCoCo reportó 100% de cobertura de líneas (16 de 16) y el chequeo pasó (`All coverage checks have been met.`), con `BUILD SUCCESS`. Al final se escribió el resumen de cobertura y se publicó el artefacto `reportes` (46.7 KB) con los reportes de Surefire y JaCoCo.

## 2. TDD: fase Red (paso 3)

Responsable: Mateo

- Commit que contiene solo la prueba NotaNecesariaTest: (hash y mensaje)
- Enlace a la ejecución en rojo: (URL)
- Captura del log del error de compilación: (imagen)
- Explicación del error: (por qué no compila y qué significa en TDD)
- Variante opcional: log del rojo por pruebas fallidas con el método vacío y comparación entre ambos logs.

## 3. TDD: fase Green (paso 3)

Responsable: Mateo

- Commit con la implementación: (hash y mensaje)
- Enlace a la ejecución en verde: (URL)
- Captura de la ejecución en verde: (imagen)
- Explicación: (qué reglas se implementaron y por qué ahora pasan las pruebas)

## 4. Rojo por cobertura (paso 4)

Responsable: Antonio

- Commit que agrega el método sin pruebas: (hash y mensaje)
- Enlace a la ejecución en rojo: (URL)
- Captura del mensaje de JaCoCo con la regla violada: (imagen)
- Explicación: (por qué el pipeline falla aunque todas las pruebas pasen)

## 5. Recuperación a verde por cobertura (paso 4)

Responsable: Antonio

- Commit con las pruebas que faltaban: (hash y mensaje)
- Enlace a la ejecución en verde: (URL)
- Captura de la ejecución en verde: (imagen)
- Explicación: (qué casos se probaron y qué verifican las aserciones)

## Historial de commits

(Captura del historial de la rama main donde se vea el orden rojo, verde, rojo, verde y los autores de cada commit.)
