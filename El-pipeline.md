Responsable: Santiago

Esta página explica, con nuestras palabras, qué hace cada bloque del archivo `.github/workflows/ci.yml` y qué papel juega el `pom.xml`. No se copia la explicación del README del profesor: se redacta lo que entendimos.

## Visión general

(2 o 3 líneas: qué problema resuelve el pipeline y qué pasa desde que alguien hace push hasta que el pipeline queda en verde o en rojo.)

## Bloques del ci.yml

| Bloque | Qué hace | Por qué es necesario |
|---|---|---|
| on: push, pull_request, workflow_dispatch | (completar) | (completar) |
| permissions: contents: read | (completar) | (completar) |
| runs-on: ubuntu-latest | (completar) | (completar) |
| actions/checkout | (completar) | (completar) |
| actions/setup-java con cache de Maven | (completar) | (completar) |
| mvn -B verify | (completar) | (completar) |
| Resumen de cobertura | (completar) | (completar) |
| actions/upload-artifact con if: always() | (completar) | (completar) |

## El papel del pom.xml

- junit-jupiter: (completar)
- maven-surefire-plugin: (completar)
- jacoco-maven-plugin (prepare-agent, report, check): (completar)
- Propiedad del umbral de cobertura (0.80): (completar)

## Diagrama del flujo

(Opcional: insertar una imagen con el flujo push, runner, build, pruebas, cobertura, artefactos, resultado.)

## Conceptos clave que usamos

(Definir con nuestras palabras: integración continua, pipeline, runner, quality gate, artefacto, rama protegida.)
