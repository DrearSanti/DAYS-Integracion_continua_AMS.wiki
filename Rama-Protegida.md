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

<img src="https://raw.githubusercontent.com/wiki/DrearSanti/DAYS-Integracion_continua_AMS/imagenes/06-ruleset-config.png" width="700" alt="Ruleset proteger-main"/>

*Figura 1. Ruleset proteger-main activo y con la bypass list vacía: nadie puede saltarse la regla.*

<img src="https://raw.githubusercontent.com/wiki/DrearSanti/DAYS-Integracion_continua_AMS/imagenes/06b-ruleset-reglas.png" width="700" alt="Reglas del ruleset"/>

*Figura 2. Reglas activas: Pull Request obligatorio, checks obligatorios, bloqueo de borrado y de force push.*

## Pull Request bloqueado

- Rama de prueba creada: prueba/bloqueo-pipeline
- Cambio que rompe el build: se agregó el archivo BloqueoPipelineTest.java con una prueba que falla a propósito (`assertEquals(1, 2)`). La rama nunca se fusionó y el archivo no está en main.
- Commit: `5378593` "Prueba de bloqueo: test que falla a propósito"
- Enlace al Pull Request: https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/pull/1 (cerrado sin fusionar)

Captura del PR con el pipeline en rojo y el botón de merge bloqueado:

<img src="https://raw.githubusercontent.com/wiki/DrearSanti/DAYS-Integracion_continua_AMS/imagenes/07-pr-bloqueado.png" width="700" alt="PR bloqueado"/>

*Figura 3. PR #1: los dos checks requeridos fallaron y el botón Merge pull request queda deshabilitado.*

<img src="https://raw.githubusercontent.com/wiki/DrearSanti/DAYS-Integracion_continua_AMS/imagenes/08-pr-checks.png" width="700" alt="Log del check fallido"/>

*Figura 4. Log del check: la prueba falla con expected <1> but was <2>, Tests run: 27, Failures: 1 y BUILD FAILURE.*

Explicación: aparecen dos checks porque el workflow se disparó dos veces, una por el push de la rama (push) y otra por abrir el Pull Request hacia main (pull_request). Los dos ejecutan el mismo job y los dos fallaron en la fase test de Maven, así que JaCoCo ni siquiera llegó a evaluar la cobertura. Como el ruleset exige el check "Build, pruebas y cobertura" en verde, GitHub marcó el Pull Request como bloqueado. No se usó ningún permiso para saltar la regla: el Pull Request se cerró sin fusionar y la rama se borró, por eso BloqueoPipelineTest.java no está en main.

## Pull Request que sí se integra

- Rama: prueba/pr-verde, que agrega el badge del pipeline al README.
- Commit: `1eada05` "Agrega badge de estado del pipeline al README"
- Enlace al PR con el pipeline en verde: https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/pull/2
- Merge commit en main: `184da9d` (Create a merge commit, sin squash ni rebase, para conservar el historial)
- Ejecución en main después del merge: https://github.com/DrearSanti/DAYS-Integracion_continua_AMS/actions/runs/38206317217 (verde)

Captura del merge permitido:

<img src="https://raw.githubusercontent.com/wiki/DrearSanti/DAYS-Integracion_continua_AMS/imagenes/09-pr-verde.png" width="700" alt="PR listo para fusionar"/>

*Figura 5. PR #2: los dos checks pasaron y el botón Merge pull request está habilitado.*

<img src="https://raw.githubusercontent.com/wiki/DrearSanti/DAYS-Integracion_continua_AMS/imagenes/10-pr-fusionado.png" width="700" alt="PR fusionado"/>

*Figura 6. PR #2 fusionado con merge commit 184da9d.*

## Qué problema evita esta protección

Sin el ruleset, cualquier integrante podría hacer push directo a main con una prueba rota o con la cobertura por debajo del umbral, y el pipeline solo avisaría después de que el daño ya está en la rama principal. Con el ruleset, todo cambio entra por Pull Request y GitHub no permite fusionarlo hasta que el check "Build, pruebas y cobertura" esté en verde. Es la tercera barrera después de la verificación local y del pipeline. El ruleset protege solo main: en otras ramas se puede hacer push aunque el pipeline falle, y ahí es justamente donde se detectan los errores antes de integrarlos.