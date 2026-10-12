Cada pregunta la redacta su responsable y Santiago consolida el texto final. La rúbrica premia que el análisis esté conectado con lo que ocurrió en nuestras propias ejecuciones y con la entrega 3 del proyecto.

## 1. Diferencia entre un pipeline en rojo por compilación, por pruebas fallidas y por cobertura

Responsable: Mateo

Los tres dejan el pipeline en rojo, pero fallan en etapas distintas de Maven y significan cosas diferentes:

- **Compilación** (CI #2): el código no se puede construir. En nuestro caso, `cannot find symbol`, porque la prueba usaba un método que no existía. No se ejecuta ninguna prueba.
- **Pruebas fallidas** (CI #3): el código compila y las pruebas corren, pero alguna aserción no se cumple (se esperaba 3.0 y llegó 0.0). El comportamiento es incorrecto.
- **Cobertura** (CI #5): compila y todas las pruebas pasan, pero `jacoco:check` encuentra que solo el 74% de las líneas fue ejecutado, por debajo del 80% exigido. El código puede estar bien; lo que falta es evidencia de que se probó.

Leer en qué paso y con qué mensaje falla el log es lo que permite saber qué arreglar.


## 2. Qué garantiza y qué no garantiza un 80% de cobertura

Un 80% garantiza que la mayoría del código se ejecutó en alguna prueba y que el código nuevo sin probar no pasa desapercibido, como vimos en CI #5. No garantiza calidad: mide ejecución, no verificación. Una prueba sin aserciones sube el porcentaje sin comprobar nada, y el 20% restante puede ser justo la lógica más delicada. Además, la cobertura de líneas no asegura que se recorrieron todas las combinaciones de condiciones ni los valores límite. Por eso las pruebas de `concepto()` se escribieron con aserciones y probando cada límite por ambos lados.

(Conectar con la página Cobertura: líneas ejecutadas contra comportamiento verificado.)

## 3. Por qué el umbral de cobertura se define en el pom.xml y no en el YAML

Responsable: Santiago

- **Una sola fuente de verdad.** El 0.80 está en una única propiedad (`jacoco.cobertura.minima`). Si también estuviera en el YAML habría dos valores que con el tiempo pueden contradecirse.
- **Mismo resultado en local y en CI.** Como el chequeo es parte de `mvn verify`, falla igual en nuestra máquina que en el runner. Si el umbral viviera solo en el YAML, un cambio podría pasar en local y fallar en el pipeline, y nos enteraríamos tarde.
- **Separación entre política y orquestación.** El build dice qué es calidad suficiente; el YAML solo dice cuándo y dónde se evalúa. Por eso el mismo pom.xml funciona en GitLab CI (carpeta `gitlab/`) cambiando solo la sintaxis del pipeline.
- **El cambio queda revisado.** Bajar el umbral exige modificar el pom.xml, lo que queda en el historial y pasa por un Pull Request.
- **Límite.** El pom.xml se puede editar en el mismo Pull Request que se quiere aprobar. Por eso la protección completa necesita además que otro integrante revise, como pide el Proyecto 3.

Decisión, en formato ADR corto: en un proyecto con local y CI, ubicamos el umbral en el build en lugar del YAML; la alternativa descartada fue un paso del pipeline que leyera el porcentaje y fallara, que solo protege en CI. La consecuencia es que cualquiera que corra `mvn verify` recibe la misma respuesta.

## 4. Qué habría que agregarle a este pipeline para cumplir la entrega 3 del proyecto

Responsable: Santiago, con aportes de Mateo y Antonio

| Requisito | Estado en este taller | Qué falta |
|---|---|---|
| Workflow en cada push y Pull Request | Cubierto (`on: push` y `pull_request` hacia main) | Copiarlo al repositorio del proyecto y ajustar rutas y versión de Java |
| Pruebas unitarias y de integración del Corte 2 | Solo unitarias (Surefire) | Ejecutar también las de integración, idealmente separadas en su propia fase (por ejemplo con maven-failsafe-plugin) |
| Umbral de cobertura del dominio de al menos 70% | Umbral de 80% sobre todo el proyecto (BUNDLE) | Medir y exigir el umbral sobre el paquete de dominio, no sobre todo el proyecto |
| Reportes como artefactos | Cubierto (`reportes` con Surefire y JaCoCo, con `if: always()`) | Mantenerlo y agregar los reportes de integración |
| Caché de dependencias y tiempo menor a 10 minutos | Caché de Maven incluida; nuestras ejecuciones tardaron menos de 30 s | Medir el tiempo real con Spring Boot y las pruebas de integración |
| main protegida con revisión de otro integrante | Ruleset con Pull Request y check obligatorio | Exigir al menos una aprobación de otro integrante |
| Badge de estado en el README | Cubierto (agregado por el PR #2, que pasó el check obligatorio) | Mantenerlo en el README del proyecto |
| Construcción de imagen Docker, escaneos de seguridad y despliegue | No incluido | Construir la imagen, escanear dependencias e imagen y desplegar automáticamente |

Faltante más importante para la calidad arquitectónica: medir el umbral sobre el dominio. En una arquitectura hexagonal como la de nuestro proyecto (Pet Finder, Spring Boot), el dominio es la parte que no depende de frameworks y concentra las reglas de negocio; un 80% global puede esconder un dominio poco probado detrás de adaptadores muy cubiertos.

Idea que evaluaremos: agregar una prueba con ArchUnit que verifique que el paquete de dominio no importa Spring ni JPA. El pipeline la ejecutaría en cada commit y funcionaría como una compuerta de la arquitectura, igual que JaCoCo lo es de la cobertura.

Decisión, en formato ADR corto: para la entrega 3 proponemos aplicar el umbral al paquete de dominio; la alternativa descartada es mantener el umbral global, que es más simple pero no dice nada de la parte crítica. La consecuencia es que los adaptadores pueden tener menos cobertura sin bloquear el build, y eso hay que compensarlo con pruebas de integración.

## Aprendizajes del equipo

**Santiago:** lo que más me sirvió fue ver que el pipeline no es magia: ejecuta el mismo `mvn verify` que yo corro en mi máquina, en una máquina limpia, y por eso su resultado es confiable. También aprendí que en un fork los workflows vienen deshabilitados y que GitHub no ejecuta los pushes recibidos mientras lo están, por eso nuestra primera ejecución fue manual. Lo que más me costó fue entender la diferencia entre las capas: qué decide el pom.xml, qué decide el YAML y qué decide el ruleset.