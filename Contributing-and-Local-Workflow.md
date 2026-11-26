# Contributing and Local Workflow

Guía operativa diaria para desarrollar, probar y enviar cambios a `Orbit-Backend`.

---

## Estrategia de Ramas

Todas las contribuciones salen de `dev` y se promueven a `main` únicamente mediante PR `dev -> main`.

```mermaid
gitGraph
    commit id: "v1.0.0"
    branch dev
    checkout dev
    branch feature/new-endpoint
    checkout feature/new-endpoint
    commit id: "feat: add route"
    checkout dev
    merge feature/new-endpoint id: "PR -> dev (ci-dev.yml)"
    checkout main
    merge dev id: "PR dev -> main (security-main.yml)" tag: "v1.0.1"
    checkout dev
    branch feature/sync-main
    checkout feature/sync-main
    merge main id: "sync release commit"
    checkout dev
    merge feature/sync-main id: "PR -> dev"
```

> [!IMPORTANT]
> `ci-dev.yml` bloquea PRs directos de `main -> dev`. Para sincronizar `dev` tras un release, crea una rama intermedia con prefijo válido (ej. `feature/sync-main`) y abre el PR hacia `dev`.

- **Prefijos recomendados:** `feature/*`, `fix/*`, `bug/*`, `chore/*`, `docs/*`, `refactor/*`, `test/*`.
- **Convención de commits:** `#### <Tipo>: <descripción concisa>` (ej. `0030 Chore: bump version to 1.0.1`).

---

## Setup Local Rápido

### Prerrequisitos
- Node.js `22+` y `npm`.
- Python 3 + compilador C++ (`make`, `g++`) para compilar el worker nativo de `mediasoup`.
- Instancia de MongoDB accesible (local o MongoDB Atlas apuntando a `/orbit`).

### Instalación y Arranque
```bash
# 1. Instalar dependencias
npm ci

# 2. Copiar plantilla de entorno y completar valores reales
cp .env.template .env

# 3. Levantar en modo desarrollo con recarga automática
npm run dev
```

### Variables Clave (`.env.template`)
| Variable | Ejemplo / Default | Uso |
|---|---|---|
| `PORT` | `3000` | Puerto HTTP y Socket.IO |
| `MONGO_URI` | `mongodb+srv://.../orbit` | Conexión MongoDB (usar BD `/orbit`, no `/test`) |
| `JWT_SECRET` | secreto seguro | Firma y verificación de JWT |
| `FRONTEND_URL` | `http://localhost:4200` | Enlaces de correo y whitelist CORS |
| `ALLOWED_ORIGINS` | lista separada por comas | Orígenes CORS adicionales |
| `GOOGLE_CLIENT_ID` | `*.apps.googleusercontent.com` | Audiencia para `POST /auth/google` |
| `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_REGION` | credenciales AWS | Subida de imágenes vía `multer-s3` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `FROM_EMAIL` | `smtp.gmail.com` / `587` | Envío de verificación y recuperación |
| `MEDIASOUP_LISTEN_IP` / `MEDIASOUP_ANNOUNCED_IP` | `0.0.0.0` / `127.0.0.1` | IP de escucha y anunciada ICE (Elastic IP en prod) |
| `MEDIASOUP_MIN_PORT` / `MEDIASOUP_MAX_PORT` | `10000` / `10100` | Rango UDP RTP/RTCP |

---

## Checklist Obligatorio Antes de Abrir un PR

Todos los comandos están verificados contra `package.json` y `.github/workflows/`:

| Comando | Qué valida | Cuándo correrlo |
|---|---|---|
| `npm run build` | Compilación limpia de TypeScript (`tsc` → `dist/`) | Antes de cada PR a `dev` |
| `npm test` | Ejecuta las 13 suites de Jest (`tests/*.test.ts`) | Durante desarrollo y antes del PR |
| `npm run test:ci` | Suite completa en modo CI + generación de `coverage/lcov.info` | Antes de promover `dev -> main` |
| `npm run audit:ci` | `npm audit --omit=dev --audit-level=high` (gate SCA) | Al agregar o actualizar dependencias |
| `docker build -t orbit-backend:local .` | Verifica compilación de Mediasoup en Alpine 3.24 + stage runtime | Al modificar `Dockerfile` o dependencias nativas |
