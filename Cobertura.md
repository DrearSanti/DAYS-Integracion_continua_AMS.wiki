# Cobertura

Responsable: Antonio

## Qué mide JaCoCo

JaCoCo instrumenta el bytecode mientras corren las pruebas y registra qué líneas se ejecutaron. La cobertura de líneas es: líneas ejecutadas por al menos una prueba ÷ líneas ejecutables totales. La regla está en el `pom.xml` (propiedad `jacoco.cobertura.minima = 0.80`) y la verifica el objetivo `jacoco:check` durante `mvn verify`.

## Antes y después

| Momento | Commit | Ejecución | Pruebas | Cobertura de líneas |
|---|---|---|---|---|
| Después del TDD | `67c57ef` | CI #4 | 16 / 16 | 100% (23 de 23) |
| Rojo por cobertura | `2a3bf7f` | CI #5 | 16 / 16 | 74.2% (23 de 31) |
| Recuperación | `447745b` | CI #6 | 26 / 26 | 100% (31 de 31) |

## Pruebas agregadas

| Entrada | Rama que cubre | Aserción |
|---|---|---|
| 5.0 | Excelente (máximo) | `assertEquals("Excelente", ...)` |
| 4.5 | Excelente (límite inferior) | `assertEquals("Excelente", ...)` |
| 4.4 | Sobresaliente (justo debajo de 4.5) | `assertEquals("Sobresaliente", ...)` |
| 4.0 | Sobresaliente (límite inferior) | `assertEquals("Sobresaliente", ...)` |
| 3.9 | Aprobado (justo debajo de 4.0) | `assertEquals("Aprobado", ...)` |
| 3.0 | Aprobado (nota aprobatoria exacta) | `assertEquals("Aprobado", ...)` |
| 2.9 | Reprobado (justo debajo de 3.0) | `assertEquals("Reprobado", ...)` |
| 0.0 | Reprobado (mínimo) | `assertEquals("Reprobado", ...)` |
| -0.1 | Entrada inválida | `assertThrows(IllegalArgumentException.class, ...)` |
| 5.1 | Entrada inválida | `assertThrows(IllegalArgumentException.class, ...)` |

Los límites se prueban por los dos lados (4.5 y 4.4, 4.0 y 3.9, 3.0 y 2.9), porque ahí es donde un `>=` mal escrito como `>` pasaría desapercibido.

## Qué garantiza y qué no el 80%

Garantiza que al menos el 80% de las líneas se ejecutó durante alguna prueba, y que si alguien agrega código sin probar, el pipeline lo detecta. No garantiza que ese código haga lo correcto: una prueba que llama a `concepto(4.5)` sin ninguna aserción también marcaría esas líneas como cubiertas y el porcentaje subiría igual. Por eso las pruebas de recuperación verifican el resultado esperado en cada caso.
