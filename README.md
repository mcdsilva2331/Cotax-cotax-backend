
# CotaX Backend (FastAPI)

API para cotações, conversão de moedas, séries temporais e alertas.

## Requisitos
- Python 3.11+
- uvicorn/fastapi
- (Opcional) Docker

## Setup
1. Crie e ative um venv
2. pip install -r requirements.txt
3. Copie `.env.example` -> `.env` e ajuste:
   BASE_CURRENCY=USD
   PROVIDER=exchangerate.host
   CACHE_TTL_SECONDS=60

4. Rode:
   uvicorn app.main:app --reload

Docs: http://localhost:8000/docs

## Testes
pytest -q

## Docker
docker compose up --build

## Endpoints
- GET /api/v1/rates?base=USD&symbols=BRL,EUR
- GET /api/v1/rates/convert?from=USD&to=BRL&amount=100
- GET /api/v1/timeseries?base=USD&quote=BRL&range=30d
- POST /api/v1/alerts (body: {base, quote, op, target})
- GET /api/v1/alerts
- DELETE /api/v1/alerts/{id}
