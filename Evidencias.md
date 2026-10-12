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

### Rojo por compilación


- Commit: `f33dcae` — "TDD Red: prueba de nota necesaria en el tercer corte"
- Ejecución: [CI #2](https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/actions/runs/38076339495)
<img width="660" height="1434" alt="image" src="https://github.com/user-attachments/assets/b9a7fd3a-1630-4f0b-ac15-c92ca06c35f8" />

*Figura 6. CI #2 en rojo: falla en el paso de compilación, antes de ejecutar las pruebas*

<img width="660" height="1434" alt="image" src="https://github.com/user-attachments/assets/70b6c7b8-99ba-46ad-a15a-a78abd38547f" />

*Figura 7. Log de CI #2: COMPILATION ERROR en testCompile, cannot find symbol para notaNecesariaTercerCorte(double,double)*

**Qué pasó:** se subió solo el archivo `NotaNecesariaTest.java`, que llama al método `notaNecesariaTercerCorte`, que todavía no existía en `CalculadoraNotas`. Al compilar las pruebas, el compilador respondió `cannot find symbol` porque no encontró ese método. Como el código ni siquiera compila, Maven se detiene antes de ejecutar cualquier prueba.

**Por qué es esperado:** en TDD primero se escribe la prueba que describe el comportamiento que queremos y después el código. Que el pipeline quede en rojo confirma que la prueba exige algo que todavía no existe; no es un fracaso, es el punto de partida del ciclo.

### Rojo por pruebas fallidas (variante opcional)

- Commit: `9ba67d8` — "TDD Red: método vacío para que compile"
- Ejecución: [CI #3](https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/actions/runs/38080135067)

<img width="660" height="1434" alt="image" src="https://github.com/user-attachments/assets/7d1b110b-b16a-413c-9ca7-ac0c02121622" />

*Figura 8. Log de CI #3: el código compila, pero Surefire reporta pruebas fallidas (There are test failures)*

**Qué pasó:** se agregó el método con `return 0;`. Ahora el proyecto compila y las pruebas sí se ejecutan, pero sus aserciones fallan porque el método no calcula nada (se esperaba, por ejemplo, 3.0 y llegó 0.0).

**Comparación:** en CI #2 el error viene del compilador y ninguna prueba corre; en CI #3 el código compila y el error viene de JUnit, que reporta qué aserción falló y con qué valores. El primero dice "falta código"; el segundo, "el código existe pero hace algo incorrecto".

## 3. TDD: fase Green (paso 3)

Responsable: Mateo

- Commit: `67c57ef` — "TDD Green: implementación de nota necesaria en el tercer corte"
- Ejecución: [CI #4](https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/actions/runs/38190739578)
- Pruebas: 16 de 16 pasando · Cobertura de líneas: **100% (23 de 23)**


<img width="660" height="1434" alt="image" src="https://github.com/user-attachments/assets/523f1229-11fb-40ca-a71e-f178245ef15b" />

*Figura 9. CI #4 en verde: todos los pasos del job se completaron*

<img width="660" height="1434" alt="image" src="https://github.com/user-attachments/assets/dcad2e8a-0304-43c8-9483-f1c3cb9bdf36" />

*Figura 10. Log de CI #4: las 16 pruebas pasan (11 existentes y 5 nuevas de NotaNecesariaTest)*
<img width="660" height="1434" alt="image" src="https://github.com/user-attachments/assets/392ef820-c66a-4d6a-bac4-0ec3d8ae6601" />

*Figura 11. Log de CI #4: se cumple el umbral de cobertura y el build termina en BUILD SUCCESS*

**Qué pasó:** se implementó `notaNecesariaTercerCorte` despejando la fórmula de la definitiva: `(3.0 - 0.3·corte1 - 0.3·corte2) / 0.4`. Se usa `BigDecimal` para evitar errores de punto flotante y se redondea hacia arriba a una décima (`RoundingMode.CEILING`), para que la nota indicada siempre alcance para aprobar; con redondeo normal se podría indicar una nota que se queda corta por centésimas. Si el resultado supera 5.0 se lanza `IllegalStateException` (ya no es posible aprobar), y si es negativo se devuelve 0.0. Las entradas se validan con el mismo método `validar` del resto de la clase. Las 5 pruebas nuevas y las 11 existentes pasan.

## 4. Rojo por cobertura (paso 4)

Responsable: Antonio

- Commit: `2a3bf7f` — "Cobertura Red: método concepto sin pruebas"
- Ejecución: [CI #5](https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/actions/runs/38201906773)
- Pruebas: 16 de 16 pasando · Cobertura de líneas: **74.2% (23 de 31)**
<img width="660" height="1434" alt="image" src="https://github.com/user-attachments/assets/77e0f8dc-d5f7-4d56-aaa7-715a64431a49" />

*Figura 12. Resumen de CI #5: cobertura de líneas 74.2% (23 de 31)*
<img width="660" height="1434" alt="image" src="https://github.com/user-attachments/assets/5d298b09-d2a8-4c0d-ad3d-ad9b45c84eac" />

*Figura 13. Log de CI #5: las 16 pruebas pasan sin fallos*

<img width="660" height="1434" alt="image" src="https://github.com/user-attachments/assets/0c146dd5-831d-4d7a-9c1b-03fb3f0644b6" />

*Figura 14. Log de CI #5: JaCoCo rompe el build porque la cobertura (0.74) está por debajo del mínimo (0.80)*

**Qué pasó:** se agregó el método `concepto()` sin ninguna prueba. Las 16 pruebas pasaron, pero ninguna ejecuta las 8 líneas nuevas, así que la cobertura bajó a 74.2%. En la fase `verify`, el objetivo `jacoco:check (verificar-umbral)` compara ese valor con el mínimo de 0.80 definido en el `pom.xml` y rompe el build con el mensaje: `Rule violated for bundle calculadora-notas: lines covered ratio is 0.74, but expected minimum is 0.80`.

El pipeline puede fallar aunque todas las pruebas pasen, porque el umbral de cobertura es una condición de calidad independiente. Los pasos "Resumen de cobertura" y "Publicar reportes" se ejecutaron aunque el build falló, gracias a `if: always()` en el YAML, así que el reporte de JaCoCo queda disponible justo cuando más se necesita.

## 5. Recuperación a verde por cobertura (paso 4)

Responsable: Antonio

- Commit: `447745b` — "Cobertura Green: pruebas de concepto"
- Ejecución: [CI #6](https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/actions/runs/38203111738)
- Pruebas: 26 de 26 pasando · Cobertura de líneas: **100% (31 de 31)**
<img width="660" height="1434" alt="image" src="https://github.com/user-attachments/assets/9a0bf712-37ef-4add-8183-8c4f7ecf5892" />

*Figura 15. CI #6 en verde: todos los pasos del job se completaron*

<img width="660" height="1434" alt="image" src="https://github.com/user-attachments/assets/b72a67a2-66c7-4e5a-a8a7-28c3ee16c923" />

*Figura 16. Log de CI #6: 26 pruebas sin fallos (21 en CalculadoraNotasTest y 5 en NotaNecesariaTest)*

<img width="660" height="1434" alt="image" src="https://github.com/user-attachments/assets/b0877bff-8027-4f6e-9c14-2f0a136c5798" />

*Figura 17. Log de CI #6: JaCoCo confirma que se cumple el umbral y el build termina en BUILD SUCCESS*


**Qué pasó:** se agregaron 10 casos de prueba para `concepto()` que recorren las cuatro ramas, sus valores límite y las entradas inválidas. Todas tienen aserciones. El log muestra `All coverage checks have been met` y `BUILD SUCCESS`, sin modificar el umbral del `pom.xml`.

> Nota: Antonio estaba en un retiro sin acceso a computador. Con su autorización y la del profesor, su parte se subió desde su cuenta con apoyo del equipo.

## Historial de commits

Responsable: Santiago

<img src="https://raw.githubusercontent.com/wiki/DrearSanti/DAYS-Integracion_continua_AMS/imagenes/11-historial-commits.png" width="700" alt="Historial de commits de main"/>

*Figura 18. Historial de main: cada commit muestra su autor y el resultado de su pipeline (check verde o X roja).*

| Orden | Commit | Autor | Mensaje | Pipeline |
|---|---|---|---|---|
| 1 | `e7dad1a` | DrearSanti | Primer pipeline: agrega integrantes.txt | Verde |
| 2 | `f33dcae` | technologybyteo | TDD Red: prueba de nota necesaria en el tercer corte | Rojo (compilación) |
| 3 | `9ba67d8` | technologybyteo | TDD Red: método vacío para que compile | Rojo (pruebas fallidas) |
| 4 | `67c57ef` | technologybyteo | TDD Green: implementación de nota necesaria en el tercer corte | Verde |
| 5 | `2a3bf7f` | antobeni07 | Cobertura Red: método concepto sin pruebas | Rojo (cobertura 74.2%) |
| 6 | `447745b` | antobeni07 | Cobertura Green: pruebas de concepto | Verde |
| 7 | `1eada05` | DrearSanti | Agrega badge de estado del pipeline al README | Verde (PR #2) |
| 8 | `184da9d` | DrearSanti | Merge pull request #2 from DrearSanti/prueba/pr-verde | Verde |

Explicación: el historial muestra el orden pedido por el taller (verde, rojo, verde, rojo, verde) y quién hizo cada paso. No se reescribió el historial: no hubo force push ni squash, y el PR #2 se integró con merge commit, por eso aparece el commit de merge `184da9d`. El commit del PR #1 (`5378593`) no está en main porque ese Pull Request se cerró sin fusionar.
