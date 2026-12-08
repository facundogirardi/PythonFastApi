# PythonFastApi

API REST de práctica hecha con **FastAPI** y **MongoDB**, a partir del curso *Hello Python* de [MoureDev](https://github.com/mouredev/Hello-Python) (sección "Backend desde cero").

## Contenido

| Router | Prefijo | Descripción |
|--------|---------|-------------|
| `products.py` | `/products` | Ejemplo básico de router |
| `users.py` | `/users`, `/user`, `/usersjson` | CRUD de usuarios en memoria |
| `basic_auth_users.py` | `/basicauth` | Autenticación OAuth2 con usuario y contraseña |
| `jwt_auth_users.py` | `/jwtauth` | Autenticación OAuth2 con tokens JWT y contraseñas hasheadas con bcrypt |
| `users_db.py` | `/userdb` | CRUD de usuarios persistido en MongoDB |

Además, `main.py` sirve archivos estáticos en `/static`.

## Requisitos

* Python 3.10 o superior
* MongoDB (local o en MongoDB Atlas) para los endpoints de `/userdb`

## Instalación

```bash
git clone https://github.com/facundogirardi/PythonFastApi.git
cd PythonFastApi
python -m venv .venv

# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

## Configuración

La conexión a MongoDB se configura con variables de entorno:

| Variable | Descripción | Valor por defecto |
|----------|-------------|-------------------|
| `MONGODB_URI` | URI de conexión | `mongodb://localhost:27017` |
| `MONGODB_DB` | Nombre de la base | `test` |

```bash
# PowerShell
$env:MONGODB_URI="mongodb+srv://<user>:<password>@<cluster>/?retryWrites=true&w=majority"

# bash
export MONGODB_URI="mongodb+srv://<user>:<password>@<cluster>/?retryWrites=true&w=majority"
```

## Ejecución

```bash
fastapi dev main.py
# o bien
uvicorn main:app --reload
```

* API: http://127.0.0.1:8000/
* Documentación interactiva (Swagger): http://127.0.0.1:8000/docs
* Documentación ReDoc: http://127.0.0.1:8000/redoc

## Actualizacion 2026

* Se agregó `requirements.txt` con FastAPI 0.165, pymongo 4.20, python-jose 3.5, passlib 1.9 y bcrypt 5
* La URI de MongoDB dejó de estar escrita en el código y ahora se lee de la variable `MONGODB_URI`
* El campo `id` del modelo `User` pasó a ser opcional con valor por defecto `None`, como requiere Pydantic 2

<!-- portfolio:start -->
---

### Más proyectos

Este repo forma parte de mi portfolio de **Go, Cloud (GCP), Python e IA aplicada a la modernización mainframe**.

| Proyecto | Qué hace | Stack |
|---|---|---|
| [legacy2go-ai](https://github.com/facundogirardi/legacy2go-ai) | Traduce Natural, COBOL y JCL a Go idiomático usando Claude | Go · IA |
| [mainframe-mcp](https://github.com/facundogirardi/mainframe-mcp) | Servidor MCP para que agentes de IA analicen JCL de z/OS | Python · MCP |
| [recordlayout-web](https://github.com/facundogirardi/recordlayout-web) | Diseños de registro COBOL/Natural en la web ([demo](https://recordlayout-web-1002593836580.us-central1.run.app/#ejemplo=MOVIM.cbl)) | Go · TypeScript · Cloud Run |
| [recordlayout](https://github.com/facundogirardi/recordlayout) | CLI de diseños de registro a JSON/CSV con totales | Go |
| [gcp-mainframe-ingest](https://github.com/facundogirardi/gcp-mainframe-ingest) | Pipeline serverless GCS → Eventarc → Cloud Run → BigQuery con Terraform | Go · GCP |
| [go-scraper](https://github.com/facundogirardi/go-scraper) | Crawler concurrente con CLI y versión web en tiempo real ([demo](https://go-scraper-web-168874281656.us-central1.run.app)) | Go · TypeScript · Cloud Run |
| [mfconv](https://github.com/facundogirardi/mfconv) | Conversor de archivos mainframe (EBCDIC, COMP-3) a CSV/JSONL | Rust |
| [go-para-natural](https://github.com/facundogirardi/go-para-natural) | Curso de Go para programadores Natural/ADABAS | Go |

[Perfil de GitHub](https://github.com/facundogirardi) · [CV](https://storage.googleapis.com/cv-facundo-2026/CV-Facundo-Girardi.pdf) · [LinkedIn](https://www.linkedin.com/in/facundo-girardi/)
<!-- portfolio:end -->
