# Terrasoft API

API REST para la gestión y compraventa de terrenos, desarrollada con FastAPI y PostgreSQL 17.

## Tecnologías

- Python 3.12 (`python:3.12-slim`)
- FastAPI y Uvicorn
- PostgreSQL 17 (`psycopg`)
- Docker y Docker Compose
- pytest y GitHub Actions

## Estructura del proyecto

```text
.
├── app/
│   ├── __init__.py
│   ├── db.py
│   └── main.py
├── tests/
│   └── test_api.py
├── .github/
│   ├── workflows/ci.yml
│   └── pull_request_template.md
├── Dockerfile
├── docker-compose.yml
├── pytest.ini
├── requirements.txt
├── requirements-dev.txt
└── .env.example
```

## Requisitos

- Docker y Docker Compose.
- Python 3.12 (solo si ejecutas las pruebas de forma local fuera de Docker).

## Configuración y ejecución

Clona el repositorio y crea tu archivo de variables de entorno a partir de la plantilla:

```bash
git clone [https://github.com/AvekkoXs/terrasoft-api.git](https://github.com/AvekkoXs/terrasoft-api.git)
cd terrasoft-api
cp .env.example .env
```

Antes de levantar el servicio fuera de pruebas locales, reemplaza el valor de `ADMIN_PASSWORD` en `.env`. Variables principales definidas en `docker-compose.yml`:

| Variable | Uso |
| --- | --- |
| `ADMIN_USER` | Usuario administrador (por defecto `admin`). |
| `ADMIN_PASSWORD` | Contraseña del usuario administrador (cambiar el valor de ejemplo). |
| `DATABASE_URL` | Cadena de conexión de la API hacia el servicio `db` (`postgresql+psycopg`). |
| `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` | Configuración del contenedor de PostgreSQL (`terrasoft` por defecto en desarrollo). |

Construye la imagen y levanta los contenedores en segundo plano:

```bash
docker compose up -d --build
```

Ambos puertos quedan enlazados únicamente a `127.0.0.1` (`8000` para la API y `5432` para PostgreSQL):

- Documentación interactiva (Swagger UI): `http://localhost:8000/docs`
- Estado del servicio: `GET http://localhost:8000/health`

Para detener los servicios conservando los datos del volumen `pgdata`:

```bash
docker compose down
```

## Pruebas

Con la base de datos en ejecución, crea un entorno virtual, instala las dependencias de desarrollo y corre `pytest`:

```bash
docker compose up -d db
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
pytest
```

## Flujo de cambios

Los cambios hacia `main` se integran mediante Pull Request (siguiendo `.github/pull_request_template.md`) y requieren que el check `test` de GitHub Actions pase antes del merge:

```bash
git switch main && git pull
git switch -c docs/nombre-del-cambio
git add . && git commit -m "docs: descripción"
git push -u origin docs/nombre-del-cambio
```
