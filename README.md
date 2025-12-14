# Tracking de pedidos entre almacenes (Full stack)

## Estructura
- `api/`: FastAPI + PostgreSQL + Alembic + pruebas.
- `app/`: Flutter (Material 3, Riverpod) con layouts phone/tablet, notificaciones locales y captura de firma.

## Backend (FastAPI)
Requisitos: Python 3.11+, PostgreSQL.

```bash
cd api
python -m venv .venv && source .venv/bin/activate  # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env  # Ajusta DATABASE_URL, PORT, UPLOAD_DIR, BASE_URL
alembic upgrade head
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
Cuando pruebes desde un dispositivo o un emulador sobre la red local, define la IP de tu máquina tanto al arrancar la app Flutter:

```
cd app
flutter run --dart-define=API_BASE_URL=http://192.168.1.15:8000 -d R52TB0C67AZ
```
Así evitás usar el `localhost` del celular/emu y la app se conecta al backend que corre en tu PC. Cambiá `192.168.1.15` por la IP que te dé `ipconfig` y también en `API_BASE_URL` si hacés un build release.

### Despliegue en Render (guía rápida)
Si querés dejar el backend público en Render (con la base `prueba_apn3`):

1. Creá la base en Render free y usá la **URI externa** como `DATABASE_URL`:

```
postgresql://prueba_apn3_user:ngLRu7hCWvH3WYTYI0BSd7LtN6jDsicZ@dpg-d4v4dgvpm1nc73bgg7ag-a.virginia-postgres.render.com/prueba_apn3
```

2. En Render → “New Web Service”, vinculá el repo (`api` como root) y definí estas variables de entorno:

```
DATABASE_URL=<la URL anterior>
BASE_URL=https://<tu-servicio>.onrender.com
CORS_ORIGINS=https://<tu-frontend>
UPLOAD_DIR=uploads
```

Si vas a guardar fotos/firma, agregá `STORAGE_PROVIDER=s3`, `S3_BUCKET`, `S3_REGION`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` y `S3_ENDPOINT` (si no usás AWS). Render free no tiene disco persistente, así que los archivos deben subirse a un bucket externo.

3. Build command: `pip install -r requirements.txt`. Start command: `python -m uvicorn app.main:app --host 0.0.0.0 --port 8000`.

4. En Flutter compilá con la URL pública:

```
cd app
flutter build apk --dart-define=API_BASE_URL=https://<tu-servicio>.onrender.com
```

Repetí el build correspondiente para iOS/web/desktop y usá la misma `API_BASE_URL`.

### Endpoints principales
- POST `/orders`
- GET `/orders` (filtros, paginación simple)
- GET `/orders/{id}`
- PUT `/orders/{id}`
- POST `/orders/{id}/status`
- POST `/orders/{id}/items`
- PUT `/orders/{id}/items/{itemId}`
- PUT `/orders/{id}/remito`
- POST `/orders/{id}/attachments` (multipart para fotos/firma)
- GET `/orders/pending/{ALMACEN}`

### Tests
```
cd api
pytest
```

### Deploy en Render (Docker)
Render puede construir directamente con el `Dockerfile` incluido:
- Build command: `docker build -t pedidos-api .`
- Start command: `docker run -p 8000:8000 pedidos-api`
- Env vars: `DATABASE_URL`, `PORT` (opcional), `UPLOAD_DIR` (se monta volumen), `BASE_URL` (URL pública para estáticos), `CORS_ORIGINS`.

## Frontend (Flutter)
Requisitos: Flutter 3.x, Android SDK.

```bash
cd app
flutter pub get
flutter run --dart-define=API_BASE_URL=http://localhost:8000
```

Notas:
- Guarda almacén y colaborador en `SharedPreferences`.
- Notificaciones locales Android para nuevos pendientes de tu almacén.
- Layout responsive: en tablet muestra master-detail (lista + detalle).
- Firma y fotos se suben por multipart al backend.

## Flujo mínimo de uso
1. Al abrir la app, selecciona almacén y nombre (se guardan).
2. Tab **Pendientes** muestra pedidos con badges `INCOMPLETO`, `SIN REMITO`, `SIN REMITO EN SISTEMA`.
3. Crear/editar pedido (cliente, origen/destino, ítems).
4. Avanzar estado o cambiarlo manualmente (pide colaborador); cada cambio genera evento.
5. Marcar cantidades enviadas/recibidas; si hay faltantes se muestra `INCOMPLETO`.
6. Completar remito físico/sistema, número, foto y notas; filtra por remito faltante.
7. Entregar con firma (signature pad) o sin firma con motivo obligatorio; se registra evento y archivo.

## Semilla rápida (opcional)
Podés crear datos de ejemplo ejecutando un script propio usando los endpoints; el esquema admite pedidos con cualquier estado y eventos asociados.
