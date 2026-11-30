# MDCGIT - Entorno de Desarrollo: Git y GitHub
**MOISÉS ALBERTO DOMÍNGUEZ CRUZ**
**IES LOS SAUCES - DAW2** (2026/2027)

*(Control de versiones de los proyectos: comandos, NetBeans, Visual Studio Code, repositorios, subproyectos, tags y releases)*

---

## Índice
- [MDCGIT - Entorno de Desarrollo: Git y GitHub](#mdcgit---entorno-de-desarrollo-git-y-github)
  - [Índice](#índice)
  - [1. Conceptos básicos](#1-conceptos-básicos)
  - [2. Configuración inicial](#2-configuración-inicial)
  - [3. Crear un repositorio y subirlo a GitHub](#3-crear-un-repositorio-y-subirlo-a-github)
    - [3.1. Crear el repositorio en GitHub](#31-crear-el-repositorio-en-github)
    - [3.2. Inicializar el repositorio local](#32-inicializar-el-repositorio-local)
    - [3.3. Fichero .gitignore](#33-fichero-gitignore)
    - [3.4. Primer commit y ramas master y developerMDC](#34-primer-commit-y-ramas-master-y-developermdc)
    - [3.5. Clonar un repositorio existente](#35-clonar-un-repositorio-existente)
    - [3.6. Añadir una licencia](#36-añadir-una-licencia)
  - [4. Comandos de Git](#4-comandos-de-git)
    - [4.1. Resumen de comandos](#41-resumen-de-comandos)
    - [4.2. Flujo diario (add, commit, push)](#42-flujo-diario-add-commit-push)
    - [4.3. Actualizar el código local (fetch y pull)](#43-actualizar-el-código-local-fetch-y-pull)
    - [4.4. Ramas](#44-ramas)
    - [4.5. Unir cambios (merge)](#45-unir-cambios-merge)
    - [4.6. Reescribir el historial (rebase)](#46-reescribir-el-historial-rebase)
    - [4.7. Dejar de subir un archivo o carpeta ya subida](#47-dejar-de-subir-un-archivo-o-carpeta-ya-subida)
  - [5. Flujo de trabajo de los proyectos (developerMDC y master)](#5-flujo-de-trabajo-de-los-proyectos-developermdc-y-master)
  - [6. Tags y releases](#6-tags-y-releases)
    - [6.1. Crear un tag](#61-crear-un-tag)
    - [6.2. Crear una release en GitHub](#62-crear-una-release-en-github)
  - [7. Pull Request](#7-pull-request)
  - [8. Subproyectos sin mezclar repositorios](#8-subproyectos-sin-mezclar-repositorios)
  - [9. Git en NetBeans](#9-git-en-netbeans)
    - [9.1. Inicializar un proyecto y subirlo](#91-inicializar-un-proyecto-y-subirlo)
    - [9.2. Clonar un repositorio](#92-clonar-un-repositorio)
    - [9.3. Uso diario](#93-uso-diario)
    - [9.4. Tags en NetBeans](#94-tags-en-netbeans)
    - [9.5. Ventana de Push: casillas en gris](#95-ventana-de-push-casillas-en-gris)
  - [10. Git en Visual Studio Code](#10-git-en-visual-studio-code)
    - [10.1. Inicializar un proyecto y subirlo](#101-inicializar-un-proyecto-y-subirlo)
    - [10.2. Clonar un repositorio](#102-clonar-un-repositorio)
    - [10.3. Uso diario](#103-uso-diario)
    - [10.4. Tags en Visual Studio Code](#104-tags-en-visual-studio-code)
  - [11. Problemas frecuentes](#11-problemas-frecuentes)

---

## 1. Conceptos básicos

| Concepto | Significado |
|---|---|
| **Repositorio** | Carpeta del proyecto con todo su historial de cambios (la carpeta oculta `.git`). |
| **Commit** | Punto de guardado del proyecto, con un mensaje que explica qué se ha cambiado. |
| **Rama (branch)** | Línea de trabajo independiente. En los proyectos se usan `master` (versión entregada) y `developerMDC` (rama de trabajo). |
| **Remoto (origin)** | Copia del repositorio en GitHub. `origin` es el nombre que se le da por defecto. |
| **Push** | Subir los commits locales a GitHub. |
| **Pull** | Bajar los cambios de GitHub y unirlos con el código local. |
| **Merge** | Unir los cambios de una rama en otra. |
| **Tag** | Etiqueta con un nombre (por ejemplo `1.0.0`) que marca un commit concreto como una versión. |
| **Release** | Publicación en GitHub de un tag, con título, descripción y el código para descargar (ZIP). |
| **Pull Request** | Propuesta en GitHub para unir una rama en otra después de revisarla. |

Formato de los mensajes de commit: `commit: Descripción del cambio`.

---

## 2. Configuración inicial

Antes del primer commit en un equipo nuevo, Git tiene que saber quién hace los cambios:

    git config --global user.name "moisesdcsauces"
    git config --global user.email "correo@ejemplo.com"
    git config --global --list

Para subir a GitHub por HTTPS no se usa la contraseña de la cuenta, sino un **Token de acceso personal**: GitHub > **Settings** > **Developer settings** > **Personal access tokens**. El token se pone en el campo de la contraseña cuando NetBeans, VS Code o la terminal lo piden.

---

## 3. Crear un repositorio y subirlo a GitHub

### 3.1. Crear el repositorio en GitHub

1.  Entrar en [GitHub](https://github.com/) y pulsar **New**.
2.  Poner el nombre del repositorio (el mismo que la carpeta del proyecto, por ejemplo `MDCDWESProyectoTema4`).
3.  **No** marcar `README`, `.gitignore` ni licencia: se crean desde el ordenador para evitar conflictos.
4.  Pulsar **Create repository** y copiar la URL (`https://github.com/moisesdcsauces/NombreRepo.git`).
5.  En la página del repositorio, en **About** (engranaje de la derecha), poner una descripción y las palabras clave (**Topics**).

### 3.2. Inicializar el repositorio local

Desde la carpeta del proyecto:

    cd D:\PROYECTOS-NETBEANS\NombreRepo
    git init

`git init` crea la carpeta oculta `.git`, donde se guarda todo el historial.

### 3.3. Fichero .gitignore

En la raíz del proyecto se crea un `.gitignore` con lo que **no** se sube a GitHub (configuración del IDE, archivos del sistema, etc.):

    /nbproject/
    .vscode/
    *.code-workspace

### 3.4. Primer commit y ramas master y developerMDC

    git add .
    git commit -m "commit: Commit inicial"
    git branch -M master
    git remote add origin https://github.com/moisesdcsauces/NombreRepo.git
    git push -u origin master

    git checkout -b developerMDC
    git push -u origin developerMDC

*   `git branch -M master`: pone el nombre `master` a la rama actual.
*   `git remote add origin URL`: conecta el repositorio local con el de GitHub.
*   `git push -u origin master`: sube la rama y la deja enlazada (`-u`), así después basta con `git push`.
*   `git checkout -b developerMDC`: crea la rama de trabajo y se cambia a ella.

### 3.5. Clonar un repositorio existente

Para descargar un repositorio de GitHub en otro equipo:

    git clone https://github.com/moisesdcsauces/NombreRepo.git
    cd NombreRepo
    git checkout developerMDC

### 3.6. Añadir una licencia

La licencia indica qué pueden hacer otras personas con el código (usarlo, copiarlo, modificarlo...). Sin licencia, aunque el repositorio sea público, nadie tiene permiso para reutilizarlo. Se guarda en un fichero `LICENSE` en la raíz del repositorio y GitHub la muestra en la página principal y en el apartado **About**.

**Desde GitHub (con plantilla):**

1.  En la página del repositorio, sobre la rama `developerMDC`: **Add file** > **Create new file**.
2.  Como nombre del fichero se escribe `LICENSE`. Al escribirlo aparece el botón **Choose a license template**.
3.  Se elige la licencia, por ejemplo **MIT License** (permite usar, copiar y modificar el código siempre que se mantenga el aviso del autor).
4.  Se revisan el año y el nombre (`moisesdcsauces`) y se pulsa **Review and submit**.
5.  Se pulsa **Commit changes...** con un mensaje (`commit: Añadida la licencia MIT`), directamente en la rama `developerMDC`.

Como el commit se ha hecho en GitHub, hay que traerlo al ordenador antes de seguir trabajando:

    git pull origin developerMDC

**Desde el ordenador:**

También se puede crear el fichero `LICENSE` en la raíz del proyecto con el texto de la licencia (por ejemplo copiado de [choosealicense.com](https://choosealicense.com/)) y subirlo como cualquier otro cambio:

    git add LICENSE
    git commit -m "commit: Añadida la licencia MIT"
    git push origin developerMDC

Si se crea el repositorio nuevo en GitHub, también se puede elegir la licencia en el desplegable **Add license** de la pantalla de creación. En ese caso el repositorio ya no está vacío, y antes del primer push hay que traer ese commit con `git pull origin master --allow-unrelated-histories`.

---

## 4. Comandos de Git

### 4.1. Resumen de comandos

| Comando | Significado |
|---|---|
| `git init` | Convierte la carpeta en un repositorio de Git. |
| `git clone URL` | Descarga un repositorio de GitHub con todo su historial. |
| `git status` | Muestra la rama actual y los archivos cambiados, preparados o sin seguimiento. |
| `git add archivo` / `git add .` | Prepara un archivo (o todos) para el siguiente commit. |
| `git commit -m "mensaje"` | Guarda los archivos preparados en un commit. |
| `git push origin rama` | Sube los commits de la rama a GitHub. |
| `git fetch` | Descarga la información de GitHub sin cambiar los archivos locales. |
| `git pull origin rama` | Descarga los cambios de GitHub y los une con los locales (`fetch` + `merge`). |
| `git log --oneline` | Muestra el historial de commits, uno por línea. |
| `git diff` | Muestra los cambios que aún no están en un commit. |
| `git branch` | Lista las ramas locales (`-a` también las de GitHub). |
| `git checkout rama` | Cambia de rama (`-b` la crea y se cambia a ella). |
| `git branch -m vieja nueva` | Renombra una rama local. |
| `git merge rama` | Une la rama indicada en la rama actual. |
| `git rebase rama` | Coloca los commits de la rama actual encima de otra. |
| `git rm -r --cached carpeta` | Deja de seguir una carpeta en Git sin borrarla del disco. |
| `git remote -v` | Muestra a qué repositorio de GitHub está conectado. |
| `git ls-remote --heads origin` | Lista las ramas que hay en GitHub. |
| `git tag 1.0.0` | Crea un tag en el commit actual. |
| `git push origin 1.0.0` | Sube el tag a GitHub. |
| `git stash` / `git stash pop` | Guarda cambios sin commit para dejar limpio el proyecto y los recupera después. |

### 4.2. Flujo diario (add, commit, push)

    git status
    git add .
    git commit -m "commit: Ejercicio04PDO modificado"
    git push origin developerMDC

*   `git push -u origin rama`: además de subir, deja la rama enlazada para que la próxima vez baste con `git push`.
*   `git push -f origin rama`: fuerza la subida y **borra de GitHub** los commits que no estén en local. Solo con mucha precaución.

### 4.3. Actualizar el código local (fetch y pull)

Cuando se trabaja desde varios ordenadores (clase y casa), antes de empezar hay que traer lo que haya en GitHub:

    git fetch
    git status
    git pull origin developerMDC

*   `git fetch`: descarga la información de GitHub pero **no** toca los archivos. Con `git status` se ve si la rama local va por detrás (*behind*) o por delante (*ahead*).
*   `git pull`: descarga los cambios y **los une** con los archivos locales.

### 4.4. Ramas

    git branch -a
    git checkout -b nueva-rama
    git checkout developerMDC
    git branch -m developer developerMDC
    git push origin --delete rama-vieja

*   `git branch -a`: ramas locales y las de GitHub (`remotes/origin/...`).
*   `git checkout -b nueva-rama`: crea la rama y se cambia a ella.
*   `git branch -m vieja nueva`: renombra la rama local. En GitHub se renombra desde **Branches** > lápiz de la rama.
*   `git push origin --delete rama`: borra la rama en GitHub.

### 4.5. Unir cambios (merge)

1.  Situarse en la rama que va a **recibir** los cambios:

        git checkout master

2.  Unir la otra rama:

        git merge developerMDC

Si las dos ramas han cambiado las mismas líneas, Git avisa de un **conflicto** (*merge conflict*) y hay que elegir en el editor qué código se queda antes de terminar el merge con un commit.

### 4.6. Reescribir el historial (rebase)

El *rebase* coloca los commits de la rama actual encima de otra rama, sin commit de unión, y deja el historial en una línea recta:

    git checkout mi-rama
    git rebase master

**Nunca** se hace rebase de commits que ya están en GitHub: solo para trabajo local que aún no se ha subido.

### 4.7. Dejar de subir un archivo o carpeta ya subida

Si una carpeta se subió por error (por ejemplo `nbproject`), añadirla al `.gitignore` no basta: hay que quitarla del repositorio sin borrarla del disco:

    git rm -r --cached nbproject
    git commit -m "commit: Eliminada la carpeta nbproject del repositorio"
    git push origin developerMDC

---

## 5. Flujo de trabajo de los proyectos (developerMDC y master)

1.  Se trabaja siempre en `developerMDC`: commit y push.
2.  Cuando el trabajo está terminado, se iguala `master` con `developerMDC`:

        git checkout master
        git merge developerMDC
        git push origin master
        git checkout developerMDC

3.  Con las dos ramas en el mismo commit, se crea el tag y la release (apartado [6](#6-tags-y-releases)).

Para comprobar que las dos ramas están iguales, en local y en GitHub:

    git fetch
    git log --oneline -1 master
    git log --oneline -1 developerMDC
    git log --oneline -1 origin/master
    git log --oneline -1 origin/developerMDC

Los cuatro deben mostrar el mismo commit.

---

## 6. Tags y releases

Un **tag** marca un commit como una versión. Una **release** es la publicación de ese tag en GitHub, con descripción y el código para descargar. Las versiones siguen el formato `MAYOR.MENOR.PARCHE` sin "v": `1.0.0`, `1.0.1` (corrección), `1.1.0` (algo nuevo).

### 6.1. Crear un tag

Desde `master` ya igualada con `developerMDC`:

    git checkout master
    git tag 1.0.0
    git push origin 1.0.0
    git tag

*   `git tag 1.0.0`: crea el tag en el commit actual.
*   `git push origin 1.0.0`: sube el tag a GitHub (los tags **no** se suben con un `git push` normal).
*   `git tag`: lista los tags.

Para borrar un tag mal creado:

    git tag -d 1.0.0
    git push origin --delete 1.0.0

### 6.2. Crear una release en GitHub

1.  En la página del repositorio, a la derecha, **Releases** > **Draft a new release** (o **Create a new release**).
2.  **Choose a tag:** el tag creado (`1.0.0`). También se puede escribir uno nuevo y GitHub lo crea sobre la rama elegida en **Target** (`master`).
3.  **Release title:** la versión (`1.0.0`).
4.  **Descripción:**

        # NombreRepo

        Descripción breve del proyecto y de lo que cambia en esta versión.

5.  Pulsar **Publish release**. GitHub añade automáticamente el código en ZIP y TAR.GZ, que es lo que se descarga para desplegar en producción.

---

## 7. Pull Request

Un *Pull Request* se hace desde la web de GitHub para proponer que una rama se una a otra después de revisarla:

1.  Crear una rama para la tarea y subirla:

        git checkout -b mi-tarea
        git push -u origin mi-tarea

2.  En GitHub aparece el botón **Compare & pull request**.
3.  Poner un título y una descripción de lo que se ha hecho y pulsar **Create pull request**.
4.  Revisar los cambios y pulsar **Merge pull request** para unir la rama en `master`.

---

## 8. Subproyectos sin mezclar repositorios

Cuando un proyecto nuevo se crea dentro de la carpeta de otro proyecto que ya tiene Git (por ejemplo dentro de `MDCProyectoDAW`), hay que evitar que el repositorio de fuera absorba los archivos del de dentro.

1.  **Crear el proyecto** en NetBeans dentro de la carpeta, por ejemplo `MDC_NuevoProyecto`.
2.  **Ignorarlo en el proyecto principal:** en el `.gitignore` de `MDCProyectoDAW` se añade la carpeta y se sube el cambio:

        /MDC_NuevoProyecto/

        git add .gitignore
        git commit -m "commit: Excluir MDC_NuevoProyecto del repositorio principal"
        git push origin developerMDC

    En NetBeans la carpeta del nuevo proyecto aparece en gris.

3.  **Inicializar el nuevo proyecto** como repositorio independiente, con su propio `.gitignore` (`/nbproject/`):

        cd MDC_NuevoProyecto
        git init

4.  **Subirlo a su propio repositorio** de GitHub, con las ramas `master` y `developerMDC`:

        git add .
        git commit -m "commit: Commit inicial de MDC_NuevoProyecto"
        git branch -M master
        git remote add origin https://github.com/moisesdcsauces/MDC_NuevoProyecto.git
        git push -u origin master
        git checkout -b developerMDC
        git push -u origin developerMDC

Así el proyecto está físicamente dentro del otro en el servidor, pero en GitHub cada uno tiene su propio repositorio e historial.

---

## 9. Git en NetBeans

### 9.1. Inicializar un proyecto y subirlo

1.  Clic derecho en el proyecto > **Versioning** > **Initialize Git Repository...** y confirmar la ruta. Los archivos aparecen en verde (sin seguimiento).
2.  Clic derecho > **Git** > **Commit...**, escribir el mensaje y pulsar **Commit**.
3.  Clic derecho > **Git** > **Remote** > **Push...**:
    *   Marcar **Specify Git Repository Location**.
    *   Poner la URL del repositorio de GitHub, el usuario y el Token en el campo de la contraseña.
    *   Elegir la rama local y terminar el asistente.

### 9.2. Clonar un repositorio

1.  Menú **Team** > **Git** > **Clone...**
2.  Poner la URL del repositorio, el usuario y el Token.
3.  Elegir la rama y la carpeta de destino (`D:\PROYECTOS-NETBEANS`).
4.  Abrir el proyecto clonado cuando NetBeans lo pregunte.

### 9.3. Uso diario

Clic derecho en el proyecto > **Git**:

| Opción | Equivale a |
|---|---|
| **Commit...** | `git add` + `git commit` |
| **Remote > Fetch** | `git fetch` |
| **Remote > Pull** | `git pull` |
| **Remote > Push** | `git push` |
| **Branch > Create Branch...** | `git branch nueva-rama` |
| **Branch > Checkout...** | `git checkout rama` |
| **Branch > Merge Revision...** | `git merge rama` |
| **Show History** | `git log` |
| **Ignore** | Añadir el archivo al `.gitignore` |
| **Refresh** | Volver a leer el estado del repositorio (por ejemplo después de cambiar una rama desde la terminal) |

Si al hacer Pull o Merge hay líneas en conflicto, NetBeans abre una herramienta visual para elegir qué cambios se quedan (**Resolve Conflicts**).

**Importante:** la subida automática al servidor de NetBeans (*Upload on Save*) solo sube los archivos que se guardan desde NetBeans. Si los archivos cambian por un pull, un merge o un cambio de rama, hay que subirlos con clic derecho > **Upload**.

### 9.4. Tags en NetBeans

1.  Situarse en `master`: clic derecho > **Git** > **Branch** > **Checkout...** > `master`.
2.  Clic derecho > **Git** > **Tag** > **Create Tag...**, poner el nombre (`1.0.0`) y la revisión (`master`).
3.  Para subirlo: **Git** > **Remote** > **Push...** y en el paso de las referencias marcar también el tag.

### 9.5. Ventana de Push: casillas en gris

En el asistente de Push, junto a cada rama aparece una letra:

*   **[A]**: rama nueva que se va a añadir a GitHub.
*   **[U]**: actualización normal de la rama.
*   **[C]**: conflicto. La rama local y la de GitHub se han separado (cada una tiene commits que la otra no tiene) y la casilla sale en gris. Hay que hacer primero **Remote > Pull** para unirlas y después el Push.
*   **[R]**: la rama existe en GitHub pero no en local; subirla así la borraría de GitHub.

**No** se pulsa *Enable destructive Actions*: hace un push forzado y borra de GitHub los commits que no estén en local.

---

## 10. Git en Visual Studio Code

El panel de control de versiones está en la barra lateral (icono de las ramas) o con `Ctrl + Shift + G`.

### 10.1. Inicializar un proyecto y subirlo

1.  En el panel de Git, pulsar **Initialize Repository**.
2.  Los archivos aparecen en **Changes**. Con el **`+`** se pasan a **Staged Changes** (equivale a `git add`).
3.  Escribir el mensaje y pulsar **Commit** (`✓`).
4.  Pulsar **Publish Branch**, elegir *Add remote* y pegar la URL del repositorio de GitHub.

### 10.2. Clonar un repositorio

1.  `Ctrl + Shift + P` > **Git: Clone**.
2.  Pegar la URL del repositorio.
3.  Elegir la carpeta de destino (`D:\PROYECTOS-VISUAL-STUDIO`) y abrir el repositorio clonado.

### 10.3. Uso diario

*   **Stage y Commit:** `+` en los archivos, mensaje y **Commit**.
*   **Sync Changes:** después del commit, el botón azul hace Pull y Push a la vez.
*   **Pull, Push y Fetch:** menú de los tres puntos `...` del panel de Git.
*   **Ramas:** el nombre de la rama actual aparece abajo a la izquierda. Al pulsarlo se puede crear una rama o cambiar a otra.

### 10.4. Tags en Visual Studio Code

1.  Cambiar a `master` desde el nombre de la rama (abajo a la izquierda).
2.  `Ctrl + Shift + P` > **Git: Create Tag**, poner el nombre (`1.0.0`) y un mensaje.
3.  `Ctrl + Shift + P` > **Git: Push Tags** para subirlo a GitHub.

---

## 11. Problemas frecuentes

| Problema | Causa | Solución |
|---|---|---|
| El push es rechazado (*rejected*, *non-fast-forward*) | En GitHub hay commits que no están en local (por ejemplo, hechos desde otro ordenador). | `git pull origin developerMDC` y después `git push`. |
| `git status` dice *ahead 1, behind 5* | Las ramas local y de GitHub se han separado. | `git pull` para unirlas antes de subir. |
| Una carpeta se sigue subiendo aunque está en el `.gitignore` | Ya estaba subida antes de añadirla. | `git rm -r --cached carpeta` y commit (apartado [4.7](#47-dejar-de-subir-un-archivo-o-carpeta-ya-subida)). |
| He hecho cambios en `master` creyendo que estaba en `developerMDC` | Rama equivocada. | Si no hay commit: `git stash`, `git checkout developerMDC`, `git stash pop`. |
| NetBeans muestra una rama que ya no existe | No ha releído el repositorio. | Clic derecho > **Git** > **Refresh**. |
| El servidor de NetBeans no tiene los cambios de un pull | *Upload on Save* solo sube lo que se guarda desde NetBeans. | Clic derecho > **Upload**. |

Autor: Moises Dominguez Cruz