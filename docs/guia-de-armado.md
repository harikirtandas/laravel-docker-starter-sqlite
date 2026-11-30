# Starter: Laravel + Docker (SQLite)

Repo plantilla mínimo para crear proyectos Laravel dockerizados sin instalar PHP ni Composer en la Mac. Un solo contenedor (PHP-CLI), SQLite como base de datos. Ideal para prototipos, pruebas rápidas o proyectos chicos.

## Filosofía

El repo **no contiene Laravel**. Contiene solo el andamiaje Docker (`Dockerfile`, `docker-compose.yml`, `Makefile`). Laravel se genera en el momento con un comando, siempre en su última versión estable. Esto evita que el starter se desactualice.

---

## 1. Estructura del repo

```
laravel-docker-starter-sqlite/
├── .gitignore
├── docker/
│   └── Dockerfile
├── docker-compose.yml
├── Makefile
├── CLAUDE.md
└── README.md
```

## 2. Crear los archivos

```bash
mkdir laravel-docker-starter-sqlite && cd laravel-docker-starter-sqlite
mkdir docker
```

### `docker/Dockerfile`

```dockerfile
FROM php:8.4-cli

RUN apt-get update && apt-get install -y \
    libzip-dev unzip git \
    && rm -rf /var/lib/apt/lists/*

RUN docker-php-ext-install pdo_sqlite bcmath zip

COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
EXPOSE 8000

CMD ["php", "artisan", "serve", "--host=0.0.0.0", "--port=8000"]
```

`--host=0.0.0.0` es obligatorio: sin eso, `artisan serve` solo escucha dentro del contenedor y no lo alcanzás desde la Mac.

### `docker-compose.yml`

```yaml
services:
  app:
    build:
      context: .
      dockerfile: docker/Dockerfile
    ports:
      - "${APP_PORT:-8000}:8000"
    volumes:
      - ./src:/var/www/html
```

`APP_PORT` te deja levantar dos proyectos a la vez sin choque de puertos (ej: `APP_PORT=8001 make up`).

### `Makefile`

> ⚠️ La indentación de cada línea de comando debe ser con **TAB**, no espacios. Si copiás y pegás y falla con "missing separator", revisá eso primero.

```makefile
.PHONY: install env up down shell fresh logs

install:
	@mkdir -p src
	@if [ ! -f src/artisan ]; then \
		echo "==> src/ vacío: creando proyecto Laravel..."; \
		docker run --rm -v "$(PWD)/src":/app -w /app composer:latest \
			create-project laravel/laravel . ; \
	elif [ ! -d src/vendor ]; then \
		echo "==> Proyecto existente sin vendor/: instalando dependencias..."; \
		docker run --rm -v "$(PWD)/src":/app -w /app composer:latest install; \
		[ -f src/.env ] || cp src/.env.example src/.env; \
	else \
		echo "==> Proyecto ya instalado, solo levantando."; \
	fi
	docker compose up -d --build
	docker compose exec app touch database/database.sqlite
	docker compose exec app php artisan migrate
	@echo "Listo -> http://localhost:8000"

up:
	docker compose up -d

down:
	docker compose down

shell:
	docker compose exec app bash

fresh:
	@read -p "Esto borra todos los datos. Escribí 'yes' para continuar: " confirm; \
	if [ "$$confirm" = "yes" ]; then \
		docker compose exec app php artisan migrate:fresh --seed; \
	else \
		echo "Cancelado."; \
	fi

logs:
	docker compose logs -f
```

**Por qué el guard en `install`:** `composer create-project` falla si el directorio no está vacío. Sin el guard, correr `make install` dos veces (por ejemplo después de un install que se cortó a mitad de camino) te deja sin forma de retomar con el mismo comando. El guard chequea `src/artisan` (el archivo que garantiza que ya hay un Laravel ahí) y decide la rama correcta: crear desde cero, instalar dependencias sobre un proyecto ya clonado, o simplemente levantar.

**Por qué el `read -p` en `fresh`:** `migrate:fresh` dropea todas las tablas. Renombrar el comando solo pospone el error a otro typo; el confirm interactivo frena el accidente real (tipear `make fresh` por reflejo) sin cambiarte el hábito muscular. Si no escribís exactamente `yes`, se cancela.

### `.gitignore`

```
src/
```

Ignorás `src/` entero: el repo es la receta, no el proyecto.

### `CLAUDE.md`

```markdown
# Convenciones de este proyecto

- Laravel vive en `src/`, no en la raíz del repo.
- Todo comando de artisan o composer se corre con `docker compose exec app ...`.
- Base de datos: SQLite en `src/database/database.sqlite`. No hay servicio de base de datos separado.
- No commitear `src/` (ver .gitignore).
```

Esto se hereda al usar el repo como template, así Claude Code arranca con contexto en cada proyecto nuevo sin que se lo expliques de nuevo.

### `README.md`

```markdown
# Laravel Docker Starter (SQLite)

Starter para crear proyectos Laravel dockerizados sin instalar PHP ni Composer localmente.

## Requisitos

- Docker Desktop corriendo.
- GitHub CLI (`gh`) si vas a crear proyectos desde este template.

## Crear un proyecto nuevo

\`\`\`bash
gh repo create mi-proyecto --template TU_USUARIO/laravel-docker-starter-sqlite --private --clone
cd mi-proyecto
make install
\`\`\`

Abrí http://localhost:8000

## Comandos

| Comando       | Qué hace                                              |
|---------------|--------------------------------------------------------|
| `make install`| Crea el proyecto (si no existe), levanta y migra      |
| `make up`     | Levanta los contenedores                               |
| `make down`   | Baja los contenedores                                  |
| `make shell`  | Abre una bash dentro del contenedor `app`              |
| `make fresh`  | Recrea la base de datos (pide confirmación)            |
| `make logs`   | Sigue los logs en vivo                                 |
```

---

## 3. Subir a GitHub

```bash
brew install gh          # si no lo tenés
gh auth login

git init
git add .
git commit -m "Laravel + Docker starter (SQLite)"
gh repo create laravel-docker-starter-sqlite --public --source=. --push
```

## 4. Marcarlo como template

```bash
gh repo edit --template
```

Esto habilita "Use this template" en GitHub: cada proyecto nuevo arranca con historia de commits propia y limpia, sin heredar la del starter.

---

## 5. Flujo de uso para cada proyecto nuevo

```bash
gh repo create mi-proyecto --template TU_USUARIO/laravel-docker-starter-sqlite --private --clone
cd mi-proyecto
make install
```

Día a día:

```bash
make up        # levantar
make shell     # entrar al contenedor
make down      # apagar todo
```

Cualquier comando de Artisan o Composer:

```bash
docker compose exec app php artisan make:controller MiControlador
docker compose exec app composer require algun/paquete
```

---

## Prompts para Claude CLI

**Generar el starter entero de una:**

> Creá un starter de Laravel dockerizado en esta carpeta, un solo servicio `app` con `php:8.4-cli`, extensiones `pdo_sqlite`, `bcmath` y `zip`, Composer copiado desde la imagen oficial, y `artisan serve --host=0.0.0.0` como comando por defecto. `docker-compose.yml` con el servicio `app`, puerto vía `APP_PORT` (default 8000) y bind mount de `./src`. `Makefile` con targets `install` (con guard: si no existe `src/artisan` crea el proyecto, si existe pero no hay `vendor/` corre `composer install`, si ya está instalado solo levanta), `up`, `down`, `shell`, `fresh` (con `read -p` de confirmación antes de `migrate:fresh`) y `logs`. `.gitignore` que ignore `src/`. Agregá `CLAUDE.md` documentando que Laravel vive en `src/` y que todo pasa por `docker compose exec app`. Laravel no se commitea.

**Extender a MySQL + Nginx más adelante:** ver el segundo archivo de esta pareja de guías.
