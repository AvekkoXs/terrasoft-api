# TERRASOFT API

FastAPI + PostgreSQL para gestión y compraventa de terrenos.

## Correr
```bash
cp .env.example .env        # y cambia la clave
docker compose up --build
```
Documentación interactiva: http://localhost:8000/docs

## Pruebas
```bash
docker compose up -d db
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
pytest
```

## Subir a GitHub (una sola vez)
```bash
git init -b main
git add .
git commit -m "chore: proyecto base"
git remote add origin URL_DE_TU_REPO
git push -u origin main
```
Luego, en Settings > Rules, protege `main`: exige Pull Request y que pase el check `test`.

## Cada cambio
```bash
git switch main && git pull
git switch -c feat/nombre-del-cambio
git add . && git commit -m "feat: descripción"
git push -u origin feat/nombre-del-cambio
```
Abre el PR, espera el CI en verde, haz merge y borra la rama.
