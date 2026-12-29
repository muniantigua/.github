# .github

Configuraciones de características administrativas y de gobernanza internas del equipo de desarrollo.

GitHub aplica las plantillas de este repositorio a los repositorios de la organización que no tengan las suyas propias.

## Plantillas de issues

Se usan al crear un issue, para que cada solicitud llegue con la información necesaria. No se permiten issues en blanco.

| Plantilla | Cuándo usarla |
|---|---|
| [Solicitud de funcionalidad](.github/ISSUE_TEMPLATE/01-feature.yml) | Para pedir una funcionalidad nueva o una mejora. |
| [Reporte de error](.github/ISSUE_TEMPLATE/02-bug.yml) | Para informar de una falla o un comportamiento inesperado. |
| [Tarea técnica](.github/ISSUE_TEMPLATE/03-task.yml) | Para trabajo de desarrollo, mantenimiento, investigación o documentación. |

## Plantilla de pull request

La [plantilla de pull request](.github/PULL_REQUEST_TEMPLATE.md) se carga al abrir un pull request. Sirve para explicar qué se hizo y por qué, indicar el tipo de cambio y relacionarlo con su ticket o requerimiento.

Es una primera versión con lo esencial. Se ampliará a medida que el equipo se acostumbre a usarla.

## Flujos de trabajo

La carpeta [workflows](.github/workflows/) reúne automatizaciones para revisar la calidad del código, la seguridad, las pruebas unitarias y los pull requests.
