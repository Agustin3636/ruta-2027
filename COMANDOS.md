# Mis comandos

Los comandos que voy aprendiendo en la Ruta Dev + IA, con qué hacen. Se escriben en la terminal de VS Code (**Terminal → Nueva terminal**).

> Antes de escribir un comando, fijate en qué carpeta está la terminal: es lo que aparece después de `PS` y antes de `>`.

> **Opciones:** lo que empieza con `-` cambia cómo funciona un comando. Por ejemplo, `-m` en `git commit`, `-v` en `node -v` o `-y` en `npm init -y`. Los espacios importan: `git add .` funciona, `git add.` no.

## Terminal (PowerShell)

| Comando | Para qué sirve | Semana |
|---|---|---|
| `cd C:\dev\ruta-2027` | Mueve la terminal a otra carpeta (*change directory*). | S01 |
| `cd ..` | Sube una carpeta, a la que contiene a la actual. | S01 |
| `ls` | Lista los archivos y carpetas de donde está parada la terminal. | S01 |
| `code .` | Abre la carpeta actual en VS Code (el `.` significa «esta carpeta»). | S01 |
| `Ctrl + C` | Corta lo que se está ejecutando o destraba la terminal. | S01 |
| `q` | Sale del visor de git, cuando abajo aparece `(END)` o `:` y no podés escribir. | S01 |
| `Espacio` / `↑` `↓` | Dentro del visor de git: bajar una página o moverse línea por línea. | S01 |

## Node y npm

| Comando | Para qué sirve | Semana |
|---|---|---|
| `winget install OpenJS.NodeJS.LTS` | Instala Node en Windows. Se hace una sola vez. | S01 |
| `node -v` | Muestra qué versión de Node tenés instalada. | S01 |
| `npm -v` | Muestra qué versión de npm tenés instalada. | S01 |
| `node s01/hola.js` | Ejecuta un archivo de JavaScript con Node. | S01 |
| `node --watch s01/variables.js` | Ejecuta el archivo y lo vuelve a ejecutar solo cada vez que guardás. Se corta con `Ctrl + C`. | S01 |
| `npm init -y` | Crea el `package.json`, la ficha del proyecto. La `-y` acepta todo por defecto. | S01 |
| `npm init @eslint/config@latest` | Asistente que instala y configura ESLint en el proyecto. | S01 |
| `npm install` | Instala las herramientas que lista `package.json` y las guarda en `node_modules`. | S01 |

## git

| Comando | Para qué sirve | Semana |
|---|---|---|
| `git clone <url> <carpeta>` | Copia un repo de GitHub a tu compu. Se hace una sola vez por repo. | S01 |
| `git status` | Muestra qué archivos cambiaron y cuáles están listos para el commit. | S01 |
| `git add .` | Elige los cambios que entran en el próximo commit. El `.` significa todos. | S01 |
| `git commit -m "mensaje"` | Guarda un backup de los cambios elegidos. La opción `-m` (de *message*) le pasa el mensaje en la misma línea. Sin `-m`, git abre un editor dentro de la terminal para que lo escribas. | S01 |
| `git push` | Sube a GitHub los commits que todavía no están allá. | S01 |
| `git push -u origin main` | El primer push de un repo: además lo deja vinculado, y después alcanza con `git push`. | S01 |
| `git branch -M main` | Le pone `main` de nombre a la rama actual. | S01 |
| `git log --oneline` | Lista tus commits, uno por línea, del más nuevo al más viejo. | S01 |
| `git diff` | Muestra qué líneas cambiaste desde el último commit. En la salida, `-` es lo que se borró y `+` lo que se agregó. | S01 |
| `git restore <archivo>` | Deja el archivo como estaba en el último commit. ⚠️ Los cambios sin commitear se pierden para siempre. | S01 |

## Atajos de VS Code

| Atajo | Para qué sirve |
|---|---|
| `Ctrl + S` | Guarda el archivo. Si la pestaña muestra un ●, hay cambios sin guardar. |
| `Ctrl + ñ` | Abre o cierra la terminal. |
| `Ctrl + ,` | Abre la configuración. |
| `Ctrl + Shift + P` | Abre la paleta de comandos para buscar cualquier acción. |
| `Ctrl + }` | Comenta o descomenta las líneas seleccionadas (en teclados en inglés es `Ctrl + /`). |
