git --version (Muestra la version de git instalada)
git help (Nos muestra caracteristicas de los comandos basicos)
git help commit (Ayuda especifica de un comando en especifico)

git config --global user.name "Roberto E. M. Austin" (Configuramos el nombre de usuario)
git config --global user.email "0315108515@miutt.edu.mx" (Configuramos el correo del usuario) 

git config --global -e (Abre el archivo donde nosotros guardamos nuestras configuraciones o cambios que se han realizado)
:q (Precionamos : para escribir algo dependiendo lo que querramos, este caso solo salir sin guardar presionamos q y enter para ejecutarlo)

git init (Empezamos a administrar un repositorio con GIT)
git status (Muestra el estatus de los archivos que contiene el repositorio)
git add . (Todo el continido forma parte del repositorio)
git add -A (Todo el continido forma parte del repositorio)
git commit -m "Primer commit de ejemplo" (Documentamos entre comillas los cambios que se han realizado)
git checkout -- . (Regresamos como estaba el contenido del repositorio desde un inicio antes de modificarlo y despues de guardar los cambios)

git add archivo.tipo (Agregamos un archivo especifico en vez de todo como se suele hacer)
git log (Muestra todo los codigos cha del repositorio)
HEAD (Es un indicador especial el cual no indica en donde estamos)

git add *.png (Agregamos todos los archivos con extencion .png)
git add css/ (Agregamos al state todos la carpeta css y todos los archivos dentro de esta)
git add "*.txt" (Agregamos todo los archivos .txt de todo el repositorio)
git add *.txt (Sin comillas dobles agrega todos los archivos .txt de solo el directorio en el que se encuentra)
git add archivo.ds otro.lsj otromas.afd (Agrega estos 3 elementos separado por un espacio)
git add pdfs/*.pdf (Agrega todos los elementos .pdf de la carpeta pdfs)
git add pdfs/ (agrega todo el contenido de la carpeta pdfs)

git log --oneline (muestra los commits separados por un salto de linea de manera vertical)
git log --oneline --decorate --all --graph (--oneline: En una linea separado, --decorate: muestra signos por tipo de elemento, --all: Se ve diferente entre ramas tags etc, --graph: Muestra diferente los commits)
git status -s O git status --short (Muestra los estados de los archivos de manera mas simplidicada y el estado es mostrado por una A(add) M(Modified) ??(Estan ahi pero aun no sabe si se van a omitir o agregar al repositorio por eso las ??))
git status -s -b (branch)(Muestra por rama el estado de los archivos)

git config --global alias.lg "log --oneline --decorate --all --graph" (Con solo escribir lg se ejecutara todo lo que contenga las comillas "AQUI")
git config --global alias.s "status -s -b" (Con solo teclear git s se ejecuta lo de las comillas)
git config --global -e (Abre el archivo global de las configuraciones que se han realizado)
git config --global -l (Abre el contenido configurado en forma de listado pero este no es el archivo solo muestra)

git diff (Muestra los cambios guardados que se han realizado antes de hacer el git add ., git add -A, git add --all)
git diff --staged (Muestra los cambios que estan en el stage o de add y antes del commit)
git reset HEAD readme.md (Borra el archivo del stage)

git commit -am "sdfhsdfhsjdfhsd" (Agrega el archivo al stagey al mismo tiempo hace el commit)
git commit --amend -m "Actualizamos el readme" (Modificamos el nombre del commit unicamente)
git reset --soft HEAD^ (Podemos modificar el contenido y despues hacer el -am para agregarlo y comentarlo sobre el anterior commit)

git commit (Unicamente al escribir este comando nos abre un archivo en el cual podemos agregar comentarios multilinea)
esc :wq (Esto sirve para guardar el archivo y salir (Esc para dejar de editar el documento) (: a la espera de la instruccion) (w: write escribele) (q: salir))
git commit --amend (Aqui abre el espacio multinea y podedemos cambiar el mensaje del commit)

git reset --soft HEAD^ (Nos regresa al commit anterior sin tocar nuestra working area incluso a apesar de que ahi cambios solo lo deja)
git reset --soft "6dd85bd" (Aplica igual pero para movernos entre codigos hash)
git commit --amend (Modificamos el ultimo commit y abre el espacio multilinea):wq

git reset --soft (Te cambia a un punto de la historia sin tocar nada y mantiendo todo en el stage pero no esta en un commit)
git reset --mixed (Te cambia a un punto de la historia tambien sin tocar nada pero no esta en el stage)
git reset --hard (Te cambia a un punto de la historia tal como lo dejaste, y elimina todo por completo aquello modificado o agregado incluyendo los hash)
git reflog (Sirve para mostrar todos los codigos hash ya que git documenta y respalda todos estos momentos de la historia)

git mv nombrearchivo.txt nuevocambionombre.txt (Renombra el nombre del archivo)
git rm nuevocambionombre.txt (Elimina el archivo)

git add -u (Actualiza los cambios de un archivo pero no se utiliza mucho este comando, pero si se requiere es recomendable primero -U y despues -A debido a que existiran archivos que aun no se agregaran al stage)

El archivo .gitignore nos ayuda a ignorar ciertos archivos que no queremos dentro del repositorio por ejemplo data.log o una carpeta carpeta/

git branch nombreRAMA (Crea una rama)
git branch (Muestra las ramas creadas)
git checkout nombreRAMA (Nos mueve a la rama en caso de que este creada)
git diff nombreRAMA master(Muestra los cambios echos)
git merge nombreRAMA (Combina los archivos de el HEAD o la rama en la que estamos con la nombreRAMA)
git merge nombreRAMA otraRama (Especificamos la combinacion de dos o mas ramas)
git branch -d nombreRAMA (Eliminamos la rama creada)

git checkout -b nombreRAMA (Crea la rama y nos movemos a ella)

Merge: Fast-Forward (Uniones sin problemas solicitando un commit)
Merge: Union automática (Estos no solicitan un nombre como tal para un commit por la union debido a que no ahi commits por combinar)
Merge: Manual Merge (Con plugins o sin plgins git marca el conflicto en el archivo donde nosotros hacemos el cambio y realizamos un nuevo commit para arreglar el problema)

Etiquetas: Son puntos de nuestra historia donde podemos marcar como versiones de nuestro repositorio

git tag nombreTagVersion1.0 (Crea tag)
git tag (Muestra las tag creadas)
git tag -d nombreTag (Elimina la tag nombreTag)
git tag -a v1.0.0 -m "Mensaje del tag al que hace referencia" (Es un tag mas especifico con -a indicamos el nombre de la tag, y con -m hacemos referencia al mensaje)
git tag -a v0.1.0 345d7de (codigo hash) -m "mensaje" (Con esto podemos hacer referencia a un punto de un hash como una version)
git show v0.1.0 (Nos muestra los datos del punto de esta TAG)
git tag show (Muestra todos los datos de todas las tag)

git stash (Guarda todos los cambios de ese momento y queda pendiente para trabajar con otra cosa, posteriormente se puede regresar a ese momento ya que fue salvado gracias a este comando y se guarda ese punto sin la necesidad de hacer commit y tambien sin necesidad de que este en el stage)
git stash list (Muestra en una lista los stash echos)
git stash pop (En caso de solo tener un stash este comando nos ayuda a regresar a ese punto del repositorio sin modificacion y tal cual estaba)
git stash apply stash@{n} (En caso de tener muchos tash podemos regresar a ellos remplazando n por el numero del stash, para saber a cual numero del stash queremos regresar tenemos que hacer la consulta mostrando la lista de los stash)
WIP: Working in Progress

git stash drop (Elimina el stash guardado)

git stash save (Es lo mismo que hacer un git stash)
git stash apply (Restaura el ultimo registro del stash)
git stash drop stash@{n} (Podemos elimiar en especifico un stash)
git stash pop (Elimina el ultimo stash y a su vez nos restaura a ese punto)
git stash pop stash@{n} (En caso de ser querer ser especificos con un stash para hacer el pop)
git stash save --keep-index (Guarda todo menos los archivos en el stage)
git stash save --include-untracked (Guarda TODO incluso los archivos nuevos a los cuales no se les ha dado seguimiento ??)
git stash --stat (Aperece informacion de todos los stash)
git stash --stat stash@{n} (Especificamos el stash que queremos ver)
git show stash (Muestra informacion un poco mas especifico del ultimo stash)
git show stash stash@{n} (Especificamos el stash que queremos ver con mas detalle)
git stash save "MENSAJE" (Con este comando podemos agregar un mensaje para especificar lo que se guarda)
git stash clear (Elimina todas las stash y no se pueden recuperar)

git rebase master (Se mueven los commits de la rama HEAD (En la RAMA que estamos) arriba de master y se colocan al principio, bajando todos los commits de master, esto sirve para evitar conflictos y no hacer el merge directamente ya que despues de hacer el rebease podemos hacer merge y probablemente no nos de conflictos, ademas de que modifica la linea del tiempo como si estos commits se hubieran echo despues de los que se hicieron en master ya que los pone encima)

git rebase -i HEAD~4 (-i es de interactive, HEAD~4 Hace referencia a los ultimos 4 commits a partir de nuestro HEAD)
squash (Si queremos juntar commits solo es necesario poner squash)

reword (nos ayuda a cambiar el mensaje de cierto commit)

git checkout -- misiones.md (Si el archivo no esta dentro de stage entonces con este comando lo dejamos como estaba antes de realizar una modificacion previamente guardada)
git reset HEAD^ (Nos ayuda a resetear el ultimo commit)
edit (en caso de querer partir un commit en varios commits podemos utilizar edit)
git rebase --continue (para finalizar los cambios echos)

git remote add origin linkSSHOHTTPS (Add es de agregar, origin es el nombre del repositorio que le damos el cual como estandar es ORIGIN y este se puede cambiar por cualquier nombre deseado)
git remote -v (Muestra los repositorios a los cuales estamos conectados)
git push -u origin master (Origin es el nombre del repositorio, master es la rama que deseamos subir a repositorio remoto, -u ayuda a que la proxima vez de hacer un push no se necesita especificar la rama)

git remote (Muestra los nombres de los repositorios remotos)

git push --tags (Al momento de hacer git push no se suben las tags por lo que ahi que subirlas por separado en otro comando)

git pull (Baja los cambios del repositorio remoto, aunque este baja los cambios y lo combina en la rama al mismo tiempo sin necesidad de hacer git fetch y despues git merge)
git pull origin master (podemos especificar hacia que nombre de repositorio y hacia cual rama)

git clone linkDelRepositorio (Clona el contenido del proyecto)
git clone linkDelRepositorio carpetadondelaqueremosnueva (Crea una carpeta y en ella almacena el contenido clonado)

git fetch (Baja los cambios del repositorio a la remota oculta y en espera de enviar estos cambios a la rama visible con un merge o bien hacemos un git pull y automaticamente hace este paso)
git pull (Es buena practica siempre antes de hacer un push un pull para actualizar todo nuestro repositorio ya que git no nos permitira subir nuestros cambios cuando detecta que en el repositorio remoto ahi cambios, una vez que se actualize con pull o con fecth luego  merge entonces podemos hacer el push para enviar nuestros cambios al repositorio remoto)

MARKDOWN (Lenguahe de marcado)
# H1
## H2
### H3
#### H4
##### H5
###### H6

Un **gran** poder requiere _una_ gran *responsabilidad* (Entre _()_ y *()* es para marcar italica o cursiva, **()** Negritas)
> Ben Parker (Muestra un estilo del autor despues de >)
1. item
2. item
3. item
* sub item
* sub item
* sub item

![Batman](url:imagen.png) (Muestra imagen)
[Ir a la imagen](URL:Imagen) (Hipervinculo para ir a ver la imagen o el link donde querramos que se dirija)

git pull -all (Baja totalmente todos los cambios y los combina)
git remote prune origin (Realiza una actualizaciones de las ramas remotas como un refresh)
git push origin :rama-misiones (Actualiza el estatus especificamente de esta rama)

ISSUES
En git para darle seguimiento a un issue podemos hacer commits
git commit -m "Chalalalalallaksfjlasdkjf closes fices #2" (#Numero 2 hace referencia al numero de seguimiento puede ser un issue un pull request etc.)
closes
resolves
fixes