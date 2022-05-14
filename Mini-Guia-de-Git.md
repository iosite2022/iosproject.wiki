# GitBash
## Terminología
Términosusados para hacer referencia a las funciones o comandos de Git.
### Stagin area
El "Stagin area" se refiere la preparación de archivos que forman parte del próximo [commit](#commit).
### Commit
Captura una instantánea de los cambios que se han hecho al proyecto.
### Push & Pull
**Push** se utiliza para cargar el contenido de la instantánea creada por medio del [commit](#commit) en el repositorio.
**Pull** se encarga de sincronizar el contenido local con el contenido remoto.
### Términos básicos
![imagen](https://user-images.githubusercontent.com/102711643/168440874-2fe32561-bc03-4fda-9dce-c146691f79c4.png)
[Términos de Git que debes conocer](https://ed.team/comunidad/terminos-de-git-que-debes-conocer)
## Flujo de trabajo
/development-process-in-github-basic-infographic/)
![imagen](https://user-images.githubusercontent.com/102711643/168440904-a9b83292-75ef-43f4-9328-0e90e8050ba0.png)
[Development process in GitHub – Basic concepts (Infographic) by Jordi Cabot 2017](https://livablesoftware.com/development-process-in-github-basic-infographic/)
## Comandos más usados y sintáxis
Lista de comandos frecuentemente usados al manejar repositorios.
### adds a file to the [staging area](#stagin-area)
```
git add fileName
```
### add all the files in a repository to the [staging area](#stagin-area)
```
git add -A
```
or
```
git add --all 
```
### [commits](#commit) the [staging area](#stagin-area) changes to the local [repository](#términos-básicos)
```
> git commit
```
### automatically stage all modified files to be committed in our [repository](#términos-básicos)
```
git commit -a
```
(allows you to skip over running “git add” on all changed files)
### add a commit message to a [commit](#commit)
```
git commit -m "feat: commit message"
```
### edit/rectify our previous [commit](#commit)
```
git commit --amend -m "feat: Add runApp() function and update init file"
```
### unstage files from [staging area](#stagin-area)
```
git reset HEAD -- path/to/file
```
### unstage everything at once
```
git reset HEAD -- .
```
### git commit example
```
git add -A
git commit -m "Commit message or changes"
git push
```
**Contenido recopilado. Créditos a quien corresponda en los vínculos anexos.**