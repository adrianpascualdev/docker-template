# docker-laravel 🐳

<p align="center">
    <img src="https://user-images.githubusercontent.com/35098175/145682384-0f531ede-96e0-44c3-a35e-32494bd9af42.png" alt="docker-laravel">
</p>
<p align="center">
    <img src="https://github.com/ucan-lab/docker-laravel/actions/workflows/laravel-create-project.yaml/badge.svg" alt="Test laravel-create-project.yml">
    <img src="https://github.com/ucan-lab/docker-laravel/actions/workflows/laravel-git-clone.yaml/badge.svg" alt="Test laravel-git-clone.yml">
    <img src="https://img.shields.io/github/license/ucan-lab/docker-laravel" alt="License">
</p>

Vale: en Arch Linux lo importante es **tener Docker + Docker Compose funcionando**, y luego seguir el flujo “Linux environment only” (UID/GID) para que los archivos no queden con permisos raros.

Abajo te dejo un despliegue “sin Task/Make” (solo Docker) y, si quieres, también con Task/Make.

---

### Instalar Docker y levantar el servicio

```bash
sudo pacman -S docker docker-compose
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker   # o cierra sesión y vuelve a entrar
docker version
docker compose version
```

> Si `docker compose` no existe pero sí `docker-compose`, entonces usa `docker-compose` en los comandos.

---

## 2) Opción A — Crear un proyecto Laravel nuevo (recomendado si empiezas de cero)

Dentro del repo `docker-laravel`:

```bash
git clone <URL_DEL_REPO_DOCKER_LARAVEL>
cd docker-laravel
```

### (Linux) Añadir UID/GID al `.env` del repo

Esto evita que `storage/` y demás queden propiedad de root.

```bash
echo "UID=$(id -u)" >> .env
echo "GID=$(id -g)" >> .env
```

### Preparar carpeta del código (según el repo, suele ser `src/`)

```bash
mkdir -p src
```

### Build + levantar contenedores

```bash
docker compose build
docker compose up -d
```

### Crear el proyecto Laravel dentro del contenedor

> Ojo: el punto `.` importa: crea Laravel dentro del volumen montado.

```bash
docker compose exec app composer create-project --prefer-dist laravel/laravel .
docker compose exec app php artisan key:generate
docker compose exec app php artisan storage:link
docker compose exec app chmod -R 777 storage bootstrap/cache
docker compose exec app php artisan migrate
```

Luego abre:

* `http://localhost`

---

## 3) Opción B — Ya tienes un proyecto Laravel existente (git clone)

Si tu Laravel ya existe (y lo montas en `src/`):

```bash
git clone <TU_REPO_LARAVEL> src
```

Luego:

```bash
echo "UID=$(id -u)" >> .env
echo "GID=$(id -g)" >> .env

docker compose build
docker compose up -d

docker compose exec app composer install
docker compose exec app cp .env.example .env
docker compose exec app php artisan key:generate
docker compose exec app php artisan storage:link
docker compose exec app chmod -R 777 storage bootstrap/cache
```

Y abre `http://localhost`.

> Si tu proyecto usa DB, normalmente también:

```bash
docker compose exec app php artisan migrate
```

---

## 4) Problemas típicos en Arch (y arreglos rápidos)

### “permission denied” en `storage/` o `bootstrap/cache`

1. Asegúrate de tener `UID/GID` en `.env`.
2. Rebuild limpio:

```bash
docker compose down
docker compose build --no-cache
docker compose up -d
```

### El puerto 80 ya está ocupado (nginx local, etc.)

* Mira qué usa el puerto:

```bash
sudo ss -lntp | grep :80
```

* O cambia el puerto en `docker-compose.yml` (por ejemplo `8080:80`) y entra a `http://localhost:8080`.

### Ver logs

```bash
docker compose ps
docker compose logs -f web
docker compose logs -f app
docker compose logs -f db
```

### Entrar al contenedor “app”

```bash
docker compose exec app bash
```

---

## 5) Si quieres usar Task o Make (opcional)

En Arch:

```bash
sudo pacman -S make
```

Para `task` (Taskfile), suele ser el paquete `go-task`:

```bash
sudo pacman -S go-task
```

Y ya podrías hacer:

```bash
task for-linux-env
task create-project
# o
make for-linux-env
make create-project
```

## Introduction

Build a simple laravel development environment with Docker Compose. Support with Windows(WSL2), macOS(Intel and Apple Silicon) and Linux.

## Usage

### Create an initial Laravel project

1. Click [Use this template](https://github.com/ucan-lab/docker-laravel/generate)
2. Git clone & change directory
3. Execute the following command

```bash
$ task for-linux-env # Linux environment only
$ task create-project

# or...

$ make for-linux-env # Linux environment only
$ make create-project

# or...

$ echo "UID=$(id -u)" >> .env # Linux environment only
$ echo "GID=$(id -g)" >> .env # Linux environment only

$ mkdir -p src
$ docker compose build
$ docker compose up -d
$ docker compose exec app composer create-project --prefer-dist laravel/laravel .
$ docker compose exec app php artisan key:generate
$ docker compose exec app php artisan storage:link
$ docker compose exec app chmod -R 777 storage bootstrap/cache
$ docker compose exec app php artisan migrate
```

http://localhost

### Create an existing Laravel project

1. Git clone & change directory
2. Execute the following command

```bash
$ task for-linux-env # Linux environment only
$ task install

# or...

$ make for-linux-env # Linux environment only
$ make install

# or...

$ echo "UID=$(id -u)" >> .env # Linux environment only
$ echo "GID=$(id -g)" >> .env # Linux environment only

$ docker compose build
$ docker compose up -d
$ docker compose exec app composer install
$ docker compose exec app cp .env.example .env
$ docker compose exec app php artisan key:generate
$ docker compose exec app php artisan storage:link
$ docker compose exec app chmod -R 777 storage bootstrap/cache
```

http://localhost

## Tips

- Read this [Taskfile](https://github.com/ucan-lab/docker-laravel/blob/main/Taskfile.yml).
- Read this [Makefile](https://github.com/ucan-lab/docker-laravel/blob/main/Makefile).
- Read this [Wiki](https://github.com/ucan-lab/docker-laravel/wiki).

## Container structures

```bash
├── app
├── web
└── db
```

### app container

- Base image
  - [php](https://hub.docker.com/_/php):8.3-fpm-bullseye
  - [composer](https://hub.docker.com/_/composer):2.7

### web container

- Base image
  - [nginx](https://hub.docker.com/_/nginx):1.26

### db container

- Base image
  - [mysql](https://hub.docker.com/_/mysql):8.4

### mailpit container

- Base image
  - [axllent/mailpit](https://hub.docker.com/r/axllent/mailpit)
