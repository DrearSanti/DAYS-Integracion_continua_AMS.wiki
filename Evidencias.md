Responsables: Santiago (ejecución en verde), Mateo (ciclo TDD), Antonio (rojo por cobertura)

Cada evidencia lleva captura de pantalla, enlace a la ejecución en la pestaña Actions y una explicación breve de lo que muestra el log. La rúbrica pide logs explicados, no solo capturas.

## 1. Primer pipeline en verde (paso 2)

Responsable: Santiago

- Commit: (hash y mensaje)
- Enlace a la ejecución: (URL)
- Captura de la ejecución completa en verde: (imagen)
- Captura del resumen con el porcentaje de cobertura: (imagen)
- Captura del artefacto reportes publicado: (imagen)
- Explicación: (qué pasos corrieron y cuánto tardó)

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
