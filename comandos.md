git init: Inicializa un nuevo repositorio de Git en la carpeta actual, creando la carpeta oculta .git para empezar a rastrear cambios.

git status: Muestra el estado actual del directorio de trabajo y del área de preparación: qué archivos han cambiado, cuáles están listos para confirmarse y en qué rama estás.

git add: Añade cambios de archivos al staging area (área de preparación) para incluirlos en el próximo commit. Usa git add . para preparar todos los cambios actuales.

git commit: Guarda una instantánea permanente de los cambios preparados en el historial local del repositorio. Suele acompañarse de un mensaje descriptivo: git commit -m "mensaje".

git log: Muestra el historial de commits del repositorio (autor, fecha, hash y mensaje), útil para revisar cómo ha evolucionado el proyecto.

git remote: Administra las conexiones con repositorios remotos (por ejemplo, origin en GitHub). Con git remote -v ves las URLs configuradas para fetch y push.

git push: Sube los commits locales confirmados a una rama de un repositorio remoto (por ejemplo, git push -u origin main).
gh auth login: Inicia sesión de forma interactiva en tu cuenta de GitHub desde la terminal y guarda las credenciales necesarias para usar la CLI.

gh repo create: Crea un repositorio nuevo en GitHub directamente desde la línea de comandos y permite vincularlo o clonar/subir tu p
