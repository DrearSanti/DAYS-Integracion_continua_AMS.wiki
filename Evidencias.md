Cada evidencia lleva captura de pantalla, enlace a la ejecución en la pestaña Actions y una explicación breve de lo que muestra el log. La rúbrica pide logs explicados, no solo capturas.

## 1. Primer pipeline en verde (paso 2)

Responsable: Santiago

- Commit: `e7dad1a` (e7dad1a73975ce55c5a80743a870804943653a54) "Primer pipeline: agrega integrantes.txt"
- Enlace a la ejecución: https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/actions/runs/38059382013

Captura de la ejecución completa en verde:

<img src="https://github.com/user-attachments/assets/944e88d7-026b-4835-8ae4-da59d6c8ef6c" width="700" alt="Ejecución Verde"/>

*Figura 1. Ejecución Verde*

Captura del resumen con el porcentaje de cobertura:

<img src="https://github.com/user-attachments/assets/9879b341-0adf-468a-b044-cf527b3a3c6d" width="700" alt="Resumen Cobertura"/>

*Figura 2. Resumen Cobertura*

Captura del artefacto reportes publicado:

<img src="https://github.com/user-attachments/assets/e22dbd3e-58e3-44b8-80e3-895b2a14c262" width="700" alt="Artefactos"/>

*Figura 3. Artefactos*

Log del paso "Compilar, probar y verificar cobertura":

<img src="https://github.com/user-attachments/assets/47892998-3f3e-43b6-872e-08280d99039d" width="700" alt="Compilar, probar y verificar cobertura"/>

*Figura 4. Compilar, probar y verificar cobertura*

Reporte de JaCoCo descargado del artefacto:

<img src="https://github.com/user-attachments/assets/10a5b95a-4895-4db6-8bcd-495e2b3a0143" width="700" alt="Reporte Jacoco"/>

*Figura 5. Reporte Jacoco*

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

## Rojo por cobertura

- Commit: `2a3bf7f` — "Cobertura Red: método concepto sin pruebas"
- Ejecución: [CI #5](https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/actions/runs/38201906773)
- Pruebas: 16 de 16 pasando · Cobertura de líneas: **74.2% (23 de 31)**

**Qué pasó:** se agregó el método `concepto()` sin ninguna prueba. Las 16 pruebas pasaron, pero ninguna ejecuta las 8 líneas nuevas, así que la cobertura bajó a 74.2%. En la fase `verify`, el objetivo `jacoco:check (verificar-umbral)` compara ese valor con el mínimo de 0.80 definido en el `pom.xml` y rompe el build con el mensaje: `Rule violated for bundle calculadora-notas: lines covered ratio is 0.74, but expected minimum is 0.80`.

El pipeline puede fallar aunque todas las pruebas pasen, porque el umbral de cobertura es una condición de calidad independiente. Los pasos "Resumen de cobertura" y "Publicar reportes" se ejecutaron aunque el build falló, gracias a `if: always()` en el YAML, así que el reporte de JaCoCo queda disponible justo cuando más se necesita.

## Recuperación a verde por cobertura

- Commit: `447745b` — "Cobertura Green: pruebas de concepto"
- Ejecución: [CI #6](https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/actions/runs/38203111738)
- Pruebas: 26 de 26 pasando · Cobertura de líneas: **[__]%**

**Qué pasó:** se agregaron 10 casos de prueba para `concepto()` que recorren las cuatro ramas, sus valores límite y las entradas inválidas. Todas tienen aserciones. El log muestra `All coverage checks have been met` y `BUILD SUCCESS`, sin modificar el umbral del `pom.xml`.

> Nota: Antonio estaba en un retiro sin acceso a computador. Con su autorización y la del profesor, su parte se subió desde su cuenta con apoyo del equipo.

