# README

Evidencia de la semama 1 de TalentOps.

- Git
- Bash

```sh
# Crear directotio y entrar en el
mkdir git_week_one && cd $_

git init

echo "console.log('Hola Mundo');" > app.js

git status

git add app.js

git commit -m "chore: initial commit"

echo "
function saludar(nombre) {
  console.log(\`Hola, \${nombre}!\`);
}

saludar('Desarrollador');
" >> app.js

git diff

git add app.js
git commit -m "feat: agregar función de saludo personalizado"

git log --oneline

git checkout HEAD~1
cat app.js

git checkout master
cat app.js

touch README.md

git add README.md
git commit -m "feat: agregar archivo README"
```
