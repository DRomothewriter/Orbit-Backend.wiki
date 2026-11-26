# Orbit-Backend

API REST, servidor de mensajería en tiempo real y SFU WebRTC para **Orbit** (plataforma de comunidades, grupos, chat y videollamadas).

> [!NOTE]
> Esta documentación refleja exactamente el código en `DRomothewriter/Orbit-Backend` (`v1.0.1`). Las rutas en desarrollo para la siguiente versión están marcadas como `[Experimental / v2]`.

---

## Stack Principal

| Capa | Tecnología | Versión (`package.json`) | Propósito |
|---|---|---|---|
| Runtime & Lenguaje | Node.js / TypeScript | Node `22` / TS `^5.9.2` | Ejecución y tipado estático |
| HTTP & API | Express + Swagger | `^5.1.0` / OpenAPI `3.1.0` | API REST y documentación en `/swagger` |
| Persistencia | MongoDB + Mongoose | `^8.18.2` | Modelos de usuarios, chats, comunidades y notificaciones |
| Tiempo Real | Socket.IO | `^4.8.1` | Presencia, chat instantáneo, notificaciones y señalización WebRTC |
| Videollamadas (SFU) | Mediasoup | `^3.19.12` | Enrutamiento RTP/RTCP de audio (`opus`) y video (`VP8`) |
| Auth & Seguridad | JWT + bcrypt + Google Auth | `^9.0.2` / `^6.0.0` / `^11.3.4` | Autenticación local, OAuth y verificación por correo |
| Media & Correo | AWS S3 (`multer-s3`) + Nodemailer | `^3.936.0` / `^10.6.1` | Imágenes de perfil/grupo/chat y correos transaccionales |
| Pruebas | Jest + Supertest + `mongodb-memory-server` | `^30.2.0` / `^7.1.4` / `^11.4.0` | Pruebas unitarias, integración y cobertura `lcov` |

---

## Arquitectura de Alto Nivel

```mermaid
flowchart LR
    FE["Orbit-Frontend (Angular SPA)"]
    NGINX["Nginx Reverse Proxy (TLS 1.2/1.3)"]

    subgraph EC2["EC2 Host (network_mode: host)"]
        API["Express REST API (:3000)"]
        WS["Socket.IO Server (:3000)"]
        SFU["Mediasoup SFU (2 C++ Workers)"]
    end

    MONGO["MongoDB (/orbit)"]
    S3["AWS S3 (Media Uploads)"]
    SMTP["SMTP / Nodemailer"]
    GOAUTH["Google OAuth2"]

    FE -->|"HTTPS REST / WSS"| NGINX
    NGINX -->|"HTTP/1.1 + Upgrade"| API
    NGINX -->|"WSS /socket.io/"| WS
    FE <-->|"UDP 10000-10100 (RTP/RTCP)"| SFU

    API --> MONGO
    API --> S3
    API --> SMTP
    API --> GOAUTH
    WS --> MONGO
    WS <-->|"Signaling"| SFU
```

---

## Mapa de Módulos (`src/`)

| Ruta | Responsabilidad |
|---|---|
| `src/index.ts` | Inicializa Express, whitelist CORS, Socket.IO, `/health`, `/swagger(.json)`, DB y 2 workers de Mediasoup |
| `src/socket.ts` | Autenticación JWT del handshake, presencia (`online`/`offline`), salas y eventos de señalización WebRTC |
| `src/config/mediasoup.config.ts` | Configuración de workers, codecs (`opus`/`VP8`), puertos UDP y `getAnnouncedIp()` |
| `src/services/mediasoup.service.ts` | Pool de workers en round-robin y creación de `Router` por sala |
| `src/services/room.service.ts` | Estado en memoria de salas de videollamada, peers, transports, producers y consumers |
| `src/app/routes.ts` | Montaje central de `/auth`, `/users`, `/groups`, `/communities`, `/messages`, `/notifications`, `/tasks` |
| `src/app/middlewares/` | `auth.ts` (JWT), `isGroupMember`, `isGroupAdmin`, `isCommunityMember`, `isCommunityAdmin`, `s3.ts`, `mail.ts` |
| `src/app/tasks/` | Módulo `[Experimental / v2]` aislado del frontend v1 |

---

## Enlaces Rápidos

- [Architecture and Features](Architecture-and-Features) — Diseño técnico, trade-offs, flujos y modelo de datos.
- [API and Contracts](API-and-Contracts) — Endpoints REST, eventos de Socket.IO y señalización Mediasoup.
- [DevSecOps and Workflows](DevSecOps-and-Workflows) — Gates de CI/CD, seguridad, supply chain y despliegue vía SSM.
- [Contributing and Local Workflow](Contributing-and-Local-Workflow) — Ramas, `.env.template` y comandos obligatorios pre-PR.
- [Troubleshooting and Runbook](Troubleshooting-and-Runbook) — Diagnóstico de WebRTC, MongoDB, Docker/Alpine y Git.
