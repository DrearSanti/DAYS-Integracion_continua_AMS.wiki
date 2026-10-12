Responsable: Santiago

Esta sección se ejecuta al final del taller, después de los pasos 3 y 4, porque con el ruleset activo ya no se puede hacer push directo a main.

## Configuración del ruleset

- Nombre: proteger-main
- Estado: Active
- Rama objetivo: la rama por defecto (main)
- Reglas activadas: Require a pull request before merging y Require status checks to pass
- Check obligatorio: Build, pruebas y cobertura
- Aprobaciones obligatorias: no se exigen en el taller, porque como dueño del repositorio no puedo aprobar mi propio Pull Request y la rúbrica pide Pull Request y check de CI. En el Proyecto 3 sí se exigirá la aprobación de otro integrante.

Captura de la configuración del ruleset:

(completar)

## Pull Request bloqueado

- Rama de prueba creada: prueba/bloqueo-pipeline
- Cambio que rompe el build: se agregó el archivo BloqueoPipelineTest.java con una prueba que falla a propósito (`assertEquals(1, 2)`). La rama nunca se fusionó y el archivo no está en main.
- Enlace al Pull Request: (completar)

Captura del PR con el pipeline en rojo y el botón de merge bloqueado:

(completar)

## Pull Request que sí se integra

- Rama: prueba/pr-verde, que agrega el badge del pipeline al README.
- Enlace al PR con el pipeline en verde: (completar)

Captura del merge permitido:

(completar)

## Qué problema evita esta protección

Sin el ruleset, cualquier integrante podría hacer push directo a main con una prueba rota o con la cobertura por debajo del umbral, y el pipeline solo avisaría después de que el daño ya está en la rama principal. Con el ruleset, todo cambio entra por Pull Request y GitHub no permite fusionarlo hasta que el check "Build, pruebas y cobertura" esté en verde. Es la tercera barrera después de la verificación local y del pipeline. El ruleset protege solo main: en otras ramas se puede hacer push aunque el pipeline falle, y ahí es justamente donde se detectan los errores antes de integrarlos.