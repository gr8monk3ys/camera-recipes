---
name: verify
description: Boots Filmcase in its lite mode (Django dev server on SQLite) and checks that the recipe explorer page is served.
---

# Verify Filmcase

Lite mode needs only `python3` and `make`: no PostgreSQL, RabbitMQ or camera.

1. Install and migrate: `make setup-lite`. It creates `.venv/`, writes `src/config/env` for SQLite and runs the migrations, ending with `Done. Run 'make start' ...`.
2. Start the server: `.venv/bin/python manage.py runserver 3201 --noreload`. (`make start` does the same on port 8000 after a `sync_library` and a `git fetch`.)
3. Check it:

   ```bash
   curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' localhost:3201/
   # 302 http://localhost:3201/recipes/
   curl -sL localhost:3201/ | grep -o '<title>.*</title>'
   # <title>Recipes</title>
   ```

4. Stop: Ctrl-C the server.

Not covered here, because they need hardware or system packages:

- Pushing to a camera (`manage.py camera_lineup`, `camera_info`) needs a Fujifilm body on USB.
- Importing images, and the tests that read EXIF, need `exiftool` on PATH (`./setup.sh lite` installs it). Without it about 190 tests fail with `FileNotFoundError: 'exiftool'`.
- `make test` defaults to PostgreSQL on 127.0.0.1:5432 with user, password and database all `fujifilm_recipes`; point it elsewhere with `DB_PORT=... make test`.
