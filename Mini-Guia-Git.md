# GitBash

## Terminología
### Commit
Captura una instantánea de los cambios que se han hecho al proyecto.
### Stagin area
El "Stagin area" se refiere la preparación de archivos que forman parte del próximo [commit](#commit)
### Términos básicos
[Términos de Git que debes conocer](https://ed.team/comunidad/terminos-de-git-que-debes-conocer)
![imagen](https://user-images.githubusercontent.com/102711643/168440874-2fe32561-bc03-4fda-9dce-c146691f79c4.png)
## Flujo de trabajo
[Development process in GitHub – Basic concepts (Infographic) by Jordi Cabot 2017](https://livablesoftware.com/development-process-in-github-basic-infographic/)
![imagen](https://user-images.githubusercontent.com/102711643/168440904-a9b83292-75ef-43f4-9328-0e90e8050ba0.png)

## Comandos más usados y sintáxis
> git add fileName
###adds a file to the [staging area](#stagin-area)
> git add -A 
or 
> git add --all 
### add all the files in a repository to the [staging area](#stagin-area)
git commit
### [commits](#commit) the [staging area](#stagin-area) changes to the local [repository](#términos-básicos)
> git commit -a
(allows you to skip over running “git add” on all changed files)
### automatically stage all modified files to be committed in our [repository](#términos-básicos)
> git commit -m "feat: commit message"
### add a commit message to a [commit](#commit)

> git commit --amend -m "feat: Add runApp() function and update init file"
### edit/rectify our previous [commit](#commit)

> git reset HEAD -- path/to/file
### unstage files from [staging area](#stagin-area)

> git reset HEAD -- .
### unstage everything at once

### git commit example
> git add -A
> git commit -m "Commit message or changes"
> git push