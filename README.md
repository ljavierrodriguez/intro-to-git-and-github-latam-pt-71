# Comandos Basicos de Git

- inicializar un nuevo repositorio

```bash
git init
```

- clonar un repositorio existente

```bash
git clone -b <branch> <url_repo>
```

- Mostrar el estado de todos los archivos

```bash
git status
```

- Añadir archivos al area de staging

```bash
git add archivo
git add -A
git add .
git add *
```

- Guardar los cambios en el repositorio local

```bash
git commit -m "mensaje"
```

- Subir los cambios al repositorio remoto

```bash
git push origin branch
```

- Obtener los cambios del repositorio remoto

```bash
git pull origin branch
```

- Registrar repositorio remoto

```bash
git remote add origin url_repo
```

- Ver el repositorio remoto

```bash
git remote -v
```

- Ver las ramas(branch) existentes

```bash
git branch
```
- Crear una nueva rama(branch)

```bash
git branch nueva_rama
git checkout -b rama
```

- Cambiar de Rama (branch)

```bash
git checkout rama
```

- Fusionar una rama con la actual

```bash
git merge rama
```
