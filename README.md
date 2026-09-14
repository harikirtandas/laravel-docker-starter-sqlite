# laravel-docker-starter-sqlite

Plantilla de GitHub para levantar un proyecto Laravel dockerizado desde cero, en cualquier máquina, con un solo comando. Usa PHP 8.4-cli + SQLite, sin servicios extra que instalar ni configurar.

Este repo **no contiene código de Laravel**. Versiona solo el andamiaje (Dockerfile, `docker-compose.yml`, Makefile) para que siempre instales la última versión estable de Laravel al momento de crear el proyecto, en vez de arrastrar una copia que se pudre con el tiempo.

## Requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (o Docker Engine + Compose plugin) corriendo.
- [GitHub CLI](https://cli.github.com/) (`gh`) si querés crear proyectos nuevos desde la terminal. Alternativa: usar el botón **"Use this template"** en GitHub.

No hace falta tener PHP, Composer ni nada más instalado en tu máquina: todo corre adentro de contenedores.

## Crear un proyecto nuevo desde este template

```bash
gh repo create mi-proyecto --template harikirtandas/laravel-docker-starter-sqlite --private --clone
cd mi-proyecto
make install
```

`make install` crea Laravel, levanta el contenedor y corre las migraciones. Al terminar, la app está en **http://localhost:8000**.

Si preferís no usar `gh`, hacé click en **"Use this template" → "Create a new repository"** en la página de GitHub del starter, cloná ese repo nuevo, y corré `make install` igual.

### Qué hace `make install` exactamente

El target es idempotente: revisa el estado de `src/` y actúa según corresponda, así que podés correrlo más de una vez sin miedo a romper nada.

| Estado de `src/` | Acción |
|---|---|
| Vacío o no existe | Corre `composer create-project laravel/laravel` para generar un Laravel nuevo |
| Tiene proyecto pero sin `vendor/` (ej: clonaste un repo que sí versiona `src/` pero ignora `vendor/`) | Corre `composer install` |
| Ya instalado (`vendor/` existe) | No reinstala nada, solo levanta el contenedor |

En los tres casos, al final levanta el contenedor, crea `database/database.sqlite` si no existe, y corre `php artisan migrate`. Esto lo hace útil también para **retomar una instalación que se cortó a mitad de camino** (por ejemplo, si se fue internet durante `composer create-project`): volvés a correr `make install` y sigue donde quedó.

## Comandos disponibles (Makefile)

| Comando | Qué hace |
|---|---|
| `make install` | Instala (o retoma la instalación de) Laravel, levanta el contenedor y migra la base. Correlo una sola vez por proyecto (después, día a día, usá `make up`). |
| `make up` | Levanta el contenedor en segundo plano. |
| `make down` | Apaga el contenedor. No borra datos: `database.sqlite` vive en `src/database/`, fuera del contenedor. |
| `make shell` | Abre una terminal `bash` dentro del contenedor. Desde ahí corrés `php artisan ...`, `composer require ...`, etc. |
| `make fresh` | Corre `migrate:fresh --seed`, es decir **borra todas las tablas** y las vuelve a crear con los seeders. Pide confirmación explícita antes de ejecutar, porque es destructivo. |

Ejemplo de uso día a día:

```bash
make up          # levantar
make shell        # entrar al contenedor
php artisan tinker
exit
make down         # apagar
```

## Por qué `src/` está gitignoreado

`src/` es donde vive el proyecto Laravel completo (código, `vendor/`, `.env`, etc.), y está en `.gitignore` a propósito. La idea de este starter es versionar la **receta** (cómo levantar Laravel con Docker), no una copia congelada del framework. Cada vez que corrés `make install` en un proyecto nuevo, bajás la versión estable más reciente de Laravel, en vez de heredar código desactualizado del template.

Si estás clonando este starter para un proyecto real que sí querés versionar completo, la idea es que **el repo del proyecto sea otro repo** (el que se crea a partir de este template), y ahí decidas si versionás `src/` o no — no se versiona en el starter en sí.

## Puertos

El puerto expuesto se controla con la variable de entorno `APP_PORT` (default `8000`). Esto te permite tener varios proyectos basados en este starter corriendo al mismo tiempo sin que choquen los puertos:

```bash
APP_PORT=8001 make up
```

## Compatibilidad Mac/Linux (permisos de archivos)

El contenedor corre como usuario no-root (`app`, UID/GID configurables por build args, default `1000`). En Mac esto es indistinto — Docker Desktop traduce el ownership al usuario del host sin importar qué UID use el contenedor. En Linux nativo (por ejemplo Ubuntu) sí importa: sin esto, `composer create-project` y el propio contenedor escribirían en `src/` como `root`, y no podrías editar o borrar esos archivos con tu usuario normal sin `sudo`.

`make install` ya pasa tu UID/GID real (`$(id -u)`/`$(id -g)`) tanto a los `docker run` efímeros de Composer como al build de la imagen (`HOST_UID`/`HOST_GID`), así que no hace falta tocar nada a mano — funciona igual en Mac y en Linux.

## Variante con MySQL + Nginx

Este starter usa SQLite por default para no depender de servicios extra. Si el proyecto necesita MySQL y Nginx, existe (o va a existir) una variante separada del template para eso — no se agrega como opción acá para mantener este starter simple.
