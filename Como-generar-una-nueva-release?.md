Para crear nuevos releases de la biblioteca tenemos un proceso semi automático.

1. Para cualquier commit en `master` el CI va a generar una nueva release en borrador (draft) con el archivo `pdepreludat.hsfiles` que stack usa como template.

1. Este archivo se puede testear haciendo `stack new proyecto-test https://github.com/uqbar-project/pdepreludat/releases/download/draft/pdepreludat.hsfiles` para **verificar que el proyecto funciona adecuadamente** (buildea y el test de ejemplo corre y falla).

1. Finalmente navegando a [la página de la release](https://github.com/uqbar-project/pdepreludat/releases/tag/draft) podemos crear un tag para esa release (de la forma `X.X.X`) y un título (el mismo nombre del tag).