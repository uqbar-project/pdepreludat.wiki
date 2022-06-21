
## Notas para el desarrollador

### Documentación de funciones

Para documentar cualquiera de las funciones utilizamos [Haddock](https://haskell-haddock.readthedocs.io/en/latest/markup.html)

### Prueba local

Si tenés el pdepreludat en tu entorno local, podés armar un template en forma local y luego generar un proyecto desde cero para ver cómo se va a ver una vez productivo:

```bash
./build_hsfiles.sh > ../template.hsfiles 
# o cualquier nombre de archivo que tenga extensión .hsfiles
cd ..
stack new proyectoX template.hsfiles
```

y luego abrir el proyecto.