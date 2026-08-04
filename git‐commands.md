# git-commands
1.- Configurar Git: Abre tu terminal y configura tu nombre de usuario y correo electrónico con los comandos:

    git config --global user.name "TuNombre"
    git config --global user.email "TuCorreo@example.com"

2.- Inicializar el repositorio local: Navega a la carpeta que deseas sincronizar usando el terminal.

    git init

3.- Conectar con tu repositorio remoto: git remote add origin https://github.com/latorredaniel/tu-repositorio.git
    
    git remote add origin https://github.com/latorredaniel/<repository_name>.git
    git remote add origin https://github.com/latorredaniel/git-commands.git

4.- Sincronizar con la versión de github

    git clone https://github.com/latorredaniel/kafka.git

4.- Agregar y confirmar los archivos: Agrega todos los archivos de la carpeta al área de preparación:
    
    git add .
    git commit -m "comandos git basicos"

5.- Subir los cambios al repositorio remoto: Asegúrate de que la rama principal se llame main (si no, cámbiala con git branch -M main).

    git push origin main
    git push -u origin main
    git push -u origin main --force

6.- Descargar version hacia el local
    
    git pull origin main
    
#-------------------------------------------------------------------------------------------------------------

# Git Workflow

## Desarrollo

```bash
git checkout feature
git pull origin feature

git status
git add .
git commit -m "Descripción del cambio"
git push origin feature
```

## Publicación

```bash
git checkout main
git pull origin main

git merge feature

git push origin main

git checkout feature
```

