# Architecture and Features

Diseño técnico de cada capacidad principal de `Orbit-Backend`, decisiones de arquitectura y flujos clave.

---

## 1. Autenticación, Verificación y OAuth

**Objetivo:** Autenticar usuarios con email/contraseña o Google OAuth emitiendo JWT firmados para REST y Socket.IO.

**Decisiones de diseño y trade-offs:**
- **Verificación obligatoria en registro local:** `POST /auth/signup` genera un código numérico de 6 dígitos (`mail.ts`) y bloquea `POST /auth/login` hasta que `isVerified: true`.
- **Google OAuth con auto-aprovisionamiento:** `POST /auth/google` verifica el `idToken` contra `GOOGLE_CLIENT_ID`; si el correo existe sin verificar, lo marca verificado automáticamente.
- **Trazabilidad explícita:** Los bloques `catch` de OAuth y JWT registran `console.error` para evitar fallos silenciosos.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as AuthController
    participant G as Google OAuth2
    participant DB as MongoDB
    participant M as Nodemailer

    alt Local Signup & Verify
        C->>A: POST /auth/signup
        A->>DB: Save User (bcrypt 10 rounds, isVerified=false)
        A->>M: Send 6-digit verification code
        C->>A: POST /auth/verify-email (or GET /auth/verify)
        A->>DB: Set isVerified=true
        C->>A: POST /auth/login
        A-->>C: 200 { token (JWT 24h), user }
    else Google OAuth
        C->>A: POST /auth/google { idToken }
        A->>G: verifyIdToken(audience=GOOGLE_CLIENT_ID)
        G-->>A: Verified payload (email, name, picture)
        A->>DB: Find or create User (isVerified=true)
        A-->>C: 200 { token (JWT 1d), user }
    end
```

---

## 2. Comunidades, Grupos, Chat y Notificaciones

**Objetivo:** Organizar conversaciones en comunidades y grupos con control de acceso por rol y entrega instantánea vía Socket.IO.

**Decisiones de diseño y trade-offs:**
- **Grupos duales:** Un `Group` sin `communityId` representa un chat directo/independiente; `createGroup` deduplica chats 1:1 existentes.
- **Auto-join de sockets activos:** Al crear un grupo, `group.controller.ts` consulta `connectedSockets` para unir a los sockets conectados a la sala `<groupId>` sin reconectar.
- **Persistencia + broadcast acoplados:** `POST /messages/` y `POST /messages/image` guardan en MongoDB (y S3 para imágenes), emiten `message` a `<groupId>` y envían `notification` a la sala `<receiverId>`.

```mermaid
sequenceDiagram
    participant U1 as Sender (Client)
    participant API as MessageController
    participant S3 as AWS S3
    participant DB as MongoDB
    participant IO as Socket.IO
    participant U2 as Group Members

    U1->>API: POST /messages/image (JWT + multipart)
    API->>S3: uploadS3.single("image")
    S3-->>API: file.location (public URL)
    API->>DB: Save Message + update Group.lastMessage
    API->>IO: emit("message") to room <groupId>
    API->>DB: Create Notification (type="message")
    API->>IO: emit("notification") to room <receiverId>
    IO-->>U2: Real-time message + notification
```

---

## 3. Videollamadas WebRTC (Mediasoup SFU)

**Objetivo:** Soportar llamadas grupales de audio y video con baja latencia usando un SFU (`mediasoup`) en lugar de topología mesh.

**Decisiones de diseño y trade-offs:**
- **2 Workers en round-robin:** `mediasoupService.initialize(2)` reparte routers entre 2 procesos C++ independientes. Si un worker muere (`died`), el proceso termina (`exit(1)`) para que Docker lo reinicie limpio.
- **Estado de salas en memoria (`RoomService`):** Reduce latencia en v1 a cambio de un único nodo activo (para escalado horizontal futuro se requerirá Redis + `PipeTransports`).
- **Aislamiento de salas:** El chat usa `<groupId>` y la llamada usa `call-<roomId>`. Al salir el último participante, `closeRoom()` libera transports y cierra el `Router`.
- **IP anunciada obligatoria:** `getAnnouncedIp()` lee `MEDIASOUP_ANNOUNCED_IP` (Elastic IP en AWS) y cae a `127.0.0.1` en local con advertencia si `NODE_ENV === 'production'`.

---

## 4. Aislamiento de Módulos y Pruebas

- **Tasks `[Experimental / v2]`:** Los endpoints `/tasks/*` están protegidos con `authMiddleware`, etiquetados explícitamente en Swagger y verificados por `tests/tasks.isolation.test.ts` para no mezclarse con el alcance v1.
- **Aislamiento de `NODE_ENV=test`:** `src/index.ts` omite `dbConnect()` y `startServer()` en entorno de pruebas para que Supertest importe `app` sin abrir puertos ni lanzar workers de Mediasoup.

---

## Modelo de Datos (Mongoose)

```mermaid
erDiagram
    User ||--o{ Friendship : "userId / friendId"
    User ||--o{ CommunityMember : "joins"
    Community ||--o{ CommunityMember : "has"
    Community ||--o{ Group : "contains (optional)"
    User ||--o{ GroupMember : "joins"
    Group ||--o{ GroupMember : "has"
    Group ||--o{ Message : "contains"
    User ||--o{ Message : "sends"
    Message ||--o{ Reaction : "receives"
    User ||--o{ Notification : "receiverId"
    Lists ||--o{ Task : "v2 experimental"
```

---

## Archivos y Módulos Clave

| Archivo | Responsabilidad |
|---|---|
| `src/index.ts` | Bootstrap HTTP, whitelist CORS (`ALLOWED_ORIGINS` + `FRONTEND_URL`), Socket.IO y Mediasoup |
| `src/socket.ts` | Handshake JWT, `connectedSockets`, presencia y handlers de señalización WebRTC |
| `src/config/mediasoup.config.ts` | Codecs (`audio/opus`, `video/VP8`), `getAnnouncedIp()` y rango UDP `10000-10100` |
| `src/services/mediasoup.service.ts` | Ciclo de vida de workers y creación de `Router` |
| `src/services/room.service.ts` | Registro de `Room`, `Peer`, transports, producers y consumers en memoria |
| `src/app/middlewares/auth.ts` | Validación `Bearer <JWT>` e inyección de `req.user` |
| `src/app/middlewares/isGroupAdmin.ts` / `isGroupMember.ts` | Autorización RBAC sobre recursos de grupo |
| `src/app/middlewares/isCommunityAdmin.ts` / `isCommunityMember.ts` | Autorización RBAC sobre recursos de comunidad |
| `src/app/middlewares/s3.ts` | Cliente S3 (`@aws-sdk/client-s3`), `uploadS3` (`image/*`) y `deleteImageFromS3` |
| `src/app/middlewares/mail.ts` | Transporter SMTP, plantillas HTML (`verification`, `reset_password`, `welcome`) y generadores de códigos/tokens |
