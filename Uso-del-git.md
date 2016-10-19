**1. 'git pull'** (actualiza mi local master con lo que hay en el master remoto)

**2.  'git status'** (lista todos los archivos modificados en mi master local)

**3. 'git add **<ruta del archivo listado en el status>**'**

**3.1. 'git add .'** (el punto me agrega todos los archivos que se me listaron en el status)

**4. 'git commit -m** "nombre/breve descripcion del cambio realizado"'

**5. 'git push'**

MERGE:
Si al hacer tirar el comando "git pull" no me permite realizarlo ya que hay cambios en el master remoto que van a pisar los cambios que realicé en el master local:

**1. 'git stash'** (guarda todos mis cambios en un pila)

**2. 'git pull'**

(Es posible que el git haga auto-merge y acomode los archivos sólo, o que hay que ir a los archivos mergeados por el  git y 'acomodar' los merge realizados por el git)

**3. 'git stash pop'** (saca todos los archivos almacenados en la pila)

**4 .**   Voy al paso 2





