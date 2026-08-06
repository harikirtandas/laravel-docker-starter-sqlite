# laravel-docker-starter

- SQLite es la base de datos por default. No hay servicio de base de datos separado.
- El código de Laravel vive en `src/`, que está gitignoreado: este repo versiona solo el andamiaje Docker, no la app.
- Todo comando de Artisan/Composer corre dentro del contenedor vía `docker compose exec app ...` (o `make shell` para entrar).
- `make install` es idempotente: detecta si `src/` está vacío, tiene proyecto sin `vendor/`, o ya está instalado, y actúa según corresponda.
