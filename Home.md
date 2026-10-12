# Taller de Integración Continua con GitHub Actions

Curso: Diseño y Arquitectura de Software, Ingeniería Informática, Universidad de La Sabana.
Profesor: César Augusto Vega Fernández.

## Propósito

Documentar la configuración, ejecución e interpretación de un pipeline de Integración Continua sobre un proyecto Java con Maven. En cada commit el pipeline compila, ejecuta las pruebas, verifica una cobertura mínima del 80% con JaCoCo y bloquea la integración a main si algo falla.

## Integrantes

| Nombre | Correo institucional | Usuario GitHub | Responsabilidad principal |
|---|---|---|---|
| Santiago Escobar | santiagoesga@unisabana.edu.co | DrearSanti | Repositorio, primer pipeline, rama protegida, explicación del pipeline |
| Mateo Ramírez | mateoraca@unisabana.edu.co | technologybyteo | Ciclo TDD en rojo y verde |
| Antonio Benítez | antonioberu@unisabana.edu.co | antobeni07 | Umbral de cobertura en rojo y recuperación a verde |

## Repositorio

- Fork del taller: https://github.com/DrearSanti/DAYS-Integracion_continua_AMS
- Ejecuciones del pipeline: https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/actions
- Repositorio original del profesor: https://github.com/CesarAVegaF312/DAYS-Integracion_continua

## Contenido del Wiki

- [El pipeline](El-pipeline): explicación de cada bloque del ci.yml y del pom.xml.
- [Evidencias](Evidencias): ejecuciones en verde y en rojo (pasos 2, 3 y 4) con sus logs.
- [Cobertura](Cobertura): reporte de JaCoCo y análisis del umbral del 80%.
- [Rama protegida](Rama-Protegida): ruleset sobre main y Pull Request bloqueado.
- [Reflexión final](Reflexión-Final): respuestas a las cuatro preguntas del taller.

## Resumen del resultado

- Pipeline: en verde en main. La última ejecución (merge del PR #2, commit `184da9d`) corrió 26 pruebas sin fallos y terminó en BUILD SUCCESS: https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/actions/runs/38206317217
- Cobertura: 100% de líneas (31 de 31) con el umbral del 80% intacto en el `pom.xml`. Durante el taller bajó a 74.2% al agregar `concepto()` sin pruebas y se recuperó con pruebas que verifican cada rama.
- Ciclo completo en el historial: primer pipeline en verde, rojo por compilación y por pruebas fallidas (TDD Red), verde (TDD Green), rojo por cobertura y recuperación a verde.
- Rama protegida: el ruleset `proteger-main` está activo y exige Pull Request y el check "Build, pruebas y cobertura". El PR #1 quedó bloqueado por una prueba fallida y se cerró sin fusionar; el PR #2 (badge del README) pasó el check y se fusionó con merge commit.