Responsable: Santiago

Esta sección se ejecuta al final del taller, después de los pasos 3 y 4, porque con el ruleset activo ya no se puede hacer push directo a main.

## Configuración del ruleset

- Nombre: proteger-main
- Estado: Active
- Rama objetivo: la rama por defecto
- Reglas activadas: Require a pull request before merging y Require status checks to pass
- Check obligatorio: Build, pruebas y cobertura
- Captura de la configuración del ruleset: (imagen)

## Pull Request bloqueado

- Rama de prueba creada: (nombre)
- Cambio que rompe el build: (descripción breve de qué prueba se rompió)
- Enlace al Pull Request: (URL)
- Captura del PR con el pipeline en rojo y el botón de merge bloqueado: (imagen)

## Pull Request que sí se integra

- Enlace al PR con el pipeline en verde: (URL)
- Captura del merge permitido: (imagen)

## Qué problema evita esta protección

(2 o 3 líneas con nuestras palabras.)
