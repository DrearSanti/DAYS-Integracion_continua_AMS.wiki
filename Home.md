# Taller de Integración Continua con GitHub Actions

Curso: Diseño y Arquitectura de Software, Ingeniería Informática, Universidad de La Sabana.

## Propósito

Documentar la configuración, ejecución e interpretación de un pipeline de Integración Continua sobre un proyecto Java con Maven. En cada commit el pipeline compila, ejecuta las pruebas, verifica una cobertura mínima del 80% con JaCoCo y bloquea la integración a main si algo falla.

## Integrantes

| Nombre | Correo institucional | Responsabilidad principal |
|---|---|---|
| Santiago Escobar | (completar) | Repositorio, primer pipeline, rama protegida, explicación del pipeline |
| Mateo (apellido) | (completar) | Ciclo TDD en rojo y verde |
| Antonio (apellido) | (completar) | Umbral de cobertura en rojo y recuperación a verde |

## Repositorio

- Fork del taller: (pegar URL del fork)
- Repositorio original del profesor: https://github.com/CesarAVegaF312/DAYS-Integracion_continua

## Contenido del Wiki

1. [El pipeline](El-pipeline): explicación de cada bloque del ci.yml y del pom.xml.
2. [Evidencias](Evidencias): ejecuciones en verde y en rojo (pasos 2, 3 y 4) con sus logs.
3. [Cobertura](Cobertura): reporte de JaCoCo y análisis del umbral del 80%.
4. [Rama protegida](Rama-protegida): ruleset sobre main y Pull Request bloqueado.
5. [Reflexión final](Reflexion-final): respuestas a las cuatro preguntas del taller.

## Resumen del resultado

(Completar al final: 3 o 4 líneas con el estado final del pipeline, el porcentaje de cobertura alcanzado y el estado de la rama protegida.)
