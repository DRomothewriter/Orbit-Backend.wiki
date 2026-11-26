# API and Contracts

Referencia exacta de endpoints REST, eventos de Socket.IO y contrato de señalización WebRTC/Mediasoup expuestos por `Orbit-Backend`.

> [!TIP]
> La especificación OpenAPI `3.1.0` está disponible en tiempo de ejecución en `GET /swagger` (UI) y `GET /swagger.json` (JSON usado también por OWASP ZAP).

---

## 1. Endpoints REST por Dominio

### Sistema y Observabilidad
| Método | Ruta | Auth | Notas |
|---|---|---|---|
| `GET` | `/` | Pública | Smoke check (`api works. Frontend en: ...`) |
| `GET` | `/health` | Pública | Healthcheck Docker/CI (`200 { status: "ok", timestamp }`) |
| `GET` | `/swagger` | Pública | Swagger UI |
| `GET` | `/swagger.json` | Pública | Esquema OpenAPI `3.1.0` |

### Auth (`/auth`) — v1
| Método | Ruta | Auth | Notas |
|---|---|---|---|
| `POST` | `/auth/login` | Pública | Email/password (`bcrypt`), exige `isVerified: true`, retorna JWT (`24h`) |
| `POST` | `/auth/signup` | Pública | Registra usuario y envía código de verificación de 6 dígitos |
| `POST` | `/auth/google` | Pública | Valida `idToken` contra `GOOGLE_CLIENT_ID`, retorna JWT (`1d`) |
| `GET` | `/auth/verify` | Pública | Verifica por `?email=&code=` y redirige `302` a `${FRONTEND_URL}/login?verified=true` |
| `POST` | `/auth/verify-email` | Pública | Verifica por JSON `{ email, code }` |
| `POST` | `/auth/resend-verification` | Pública | Regenera y reenvía código de 6 dígitos |
| `POST` | `/auth/forgot-password` | Pública | Genera token hex de 32 bytes (expira en 1h) y envía correo |
| `POST` | `/auth/reset-password` | Pública | Valida `resetPasswordToken` vigente y actualiza hash de contraseña |

### Users & Friendships (`/users`) — v1
| Método | Ruta | Auth / Middlewares | Notas |
|---|---|---|---|
| `GET` | `/users/` | Pública | Lista todos los usuarios (`id`, `name`) |
| `GET` | `/users/my-user` | `authMiddleware` | Perfil del usuario autenticado |
| `GET` | `/users/friends` | `authMiddleware` | Lista amistades con `status: "accepted"` |
| `GET` | `/users/search` | `authMiddleware` | Búsqueda por query string (`?username=...`) |
| `GET` | `/users/received-requests` | `authMiddleware` | Solicitudes de amistad entrantes pendientes |
| `GET` | `/users/:userId` | `authMiddleware` | Obtiene usuario por ID |
| `PUT` | `/users/change-user-status/:status` | `authMiddleware` | Cambia estado (`online`, `working`, `offline`) |
| `PUT` | `/users/edit-username` | `authMiddleware` | Actualiza `username` |
| `PUT` | `/users/edit-profile-image` | `authMiddleware`, `uploadS3.single('image')` | Sube y reemplaza avatar en S3 |
| `PUT` | `/users/updateUser` | `authMiddleware` | Modifica campos del perfil |
| `DELETE` | `/users/deleteUser/:userId` | `authMiddleware` | Elimina usuario por ID |
| `POST` | `/users/friend-request` | `authMiddleware` | Envía solicitud (`{ friendId }`) |
| `PUT` | `/users/accept-friend` | `authMiddleware` | Acepta solicitud (`{ friendshipId }`) |
| `PUT` | `/users/block-friend` | `authMiddleware` | Bloquea amigo (`{ friendId }`) |
| `PUT` | `/users/mute-friend` | `authMiddleware` | Silencia amigo (`{ friendId }`) |
| `DELETE` | `/users/delete-friendship` | `authMiddleware` | Elimina amistad (`{ friendshipId }`) |

### Groups (`/groups`) — v1
| Método | Ruta | Auth / Middlewares | Notas |
|---|---|---|---|
| `GET` | `/groups/all-my-groups` | `authMiddleware` | Todos los grupos del usuario (usado al conectar Socket.IO) |
| `GET` | `/groups/my-groups` | `authMiddleware` | Grupos directos / fuera de comunidad |
| `GET` | `/groups/my-community-groups/:communityId` | `authMiddleware` | Grupos del usuario dentro de una comunidad |
| `GET` | `/groups/my-group-member/:groupId` | `authMiddleware`, `isGroupMember` | Registro `GroupMember` del usuario actual |
| `GET` | `/groups/group-members/:groupId` | `authMiddleware`, `isGroupMember` | Lista de miembros del grupo |
| `GET` | `/groups/:groupId` | `authMiddleware`, `isGroupMember` | Detalle del grupo |
| `POST` | `/groups/` | `authMiddleware` | Crea grupo (deduplica 1:1) y une sockets conectados a `<groupId>` |
| `POST` | `/groups/add-groupmembers` | `authMiddleware`, `isGroupAdmin` | Agrega miembros al grupo |
| `PUT` | `/groups/change-group-info` | `authMiddleware`, `isGroupAdmin` | Actualiza metadatos del grupo |
| `PUT` | `/groups/edit-topic/:groupId` | `authMiddleware`, `isGroupAdmin` | Edita el título/topic del grupo |
| `PUT` | `/groups/edit-group-image/:groupId` | `authMiddleware`, `isGroupAdmin`, `uploadS3.single('image')` | Actualiza imagen del grupo en S3 |
| `PUT` | `/groups/:groupId/make-admin/:groupMemberId` | `authMiddleware`, `isGroupAdmin` | Promueve miembro a `admin` |
| `DELETE` | `/groups/:groupId` | `authMiddleware`, `isGroupAdmin` | Elimina el grupo |
| `DELETE` | `/groups/:groupId/remove-member/:groupMemberId` | `authMiddleware`, `isGroupAdmin` | Expulsa a un miembro del grupo |
| `DELETE` | `/groups/:groupId/leave-group` | `authMiddleware` | Abandona el grupo |

### Communities (`/communities`) — v1
| Método | Ruta | Auth / Middlewares | Notas |
|---|---|---|---|
| `GET` | `/communities/my-communities` | `authMiddleware` | Comunidades del usuario |
| `GET` | `/communities/community-members/:communityId` | `authMiddleware`, `isCommunityMember` | Lista de miembros |
| `GET` | `/communities/:communityId` | `authMiddleware`, `isCommunityMember` | Detalle de la comunidad |
| `POST` | `/communities/` | `authMiddleware` | Crea comunidad |
| `POST` | `/communities/add-communityMembers` | `authMiddleware`, `isCommunityAdmin` | Agrega miembros |
| `PUT` | `/communities/change-community-info` | `authMiddleware`, `isCommunityAdmin` | Edita nombre/imagen |
| `DELETE` | `/communities/:communityId` | `authMiddleware`, `isCommunityAdmin` | Elimina comunidad |
| `DELETE` | `/communities/:communityId/remove-communityMember/:userId` | `authMiddleware`, `isCommunityAdmin` | Remueve miembro |

### Messages & Reactions (`/messages`) — v1
| Método | Ruta | Auth / Middlewares | Notas |
|---|---|---|---|
| `GET` | `/messages/groupMessages/:groupId` | `authMiddleware`, `isGroupMember` | Mensajes paginados (`?page=1`, 100 por página, orden ascendente) |
| `GET` | `/messages/:messageId` | `authMiddleware` | Obtiene mensaje por ID |
| `POST` | `/messages/` | `authMiddleware`, `isGroupMember` | Crea mensaje de texto/evento y emite `message` + `notification` |
| `POST` | `/messages/image` | `authMiddleware`, `isGroupMember`, `uploadS3.single('image')` | Sube imagen a S3 y emite `message` (`type: "image"`) |
| `POST` | `/messages/reaction` | `authMiddleware` | Agrega reacción con emoji |
| `PUT` | `/messages/:messageId` | `authMiddleware` | Edita mensaje |
| `DELETE` | `/messages/:messageId` | `authMiddleware` | Elimina mensaje |
| `DELETE` | `/messages/reaction/:reactionId` | `authMiddleware` | Elimina reacción |

### Notifications (`/notifications`) — v1
| Método | Ruta | Auth | Notas |
|---|---|---|---|
| `POST` | `/notifications/` | `authMiddleware` | Crea notificación |
| `GET` | `/notifications/my-unseen` | `authMiddleware` | Notificaciones no leídas |
| `GET` | `/notifications/all` | `authMiddleware` | Historial completo del usuario |
| `PUT` | `/notifications/seen` | `authMiddleware` | Marca notificación como vista (`?id=<notificationId>`) |
| `DELETE` | `/notifications/:notificationId` | `authMiddleware` | Elimina notificación |

### Tasks (`/tasks`) — `[Experimental / v2]`
> [!WARNING]
> Rutas experimentales etiquetadas como `Tasks [Experimental / v2]` en Swagger. No son consumidas por `Orbit-Frontend` en v1.

| Método | Ruta | Auth | Notas |
|---|---|---|---|
| `POST` | `/tasks/` | `authMiddleware` | `[Experimental / v2]` Crear tarea |
| `GET` | `/tasks/:taskId` | `authMiddleware` | `[Experimental / v2]` Consultar tarea por ID |
| `PUT` | `/tasks/modifyTask` | `authMiddleware` | `[Experimental / v2]` Modificar tarea |
| `DELETE` | `/tasks/:taskId` | `authMiddleware` | `[Experimental / v2]` Eliminar tarea |

---

## 2. Contrato de Socket.IO

### Handshake y Salas
- **Autenticación:** `socket.handshake.auth.token` (JWT verificado con `JWT_SECRET`).
- **Query inicial:** `groupIds` (JSON array de IDs) y `user` (JSON serializado).
- **Salas automáticas:** `<userId>` (notificaciones), `<groupId>` (mensajes y alertas de llamada), `call-<roomId>` (participantes activos en WebRTC).

### Eventos Client → Server
| Evento | Payload | Respuesta / Efecto en Servidor |
|---|---|---|
| `joinCallRoom` | `{ roomId, peerId, group }` | Crea/obtiene `Room` + `Router`, une a `call-<roomId>`, emite `call-starting`, `callRoomJoined` y `newPeerInCall` |
| `createWebRtcTransport` | `{ roomId, consumer }` | Crea `WebRtcTransport` y devuelve `{ id, iceParameters, iceCandidates, dtlsParameters }` en callback |
| `connectTransport` | `{ transportId, dtlsParameters }` | Conecta DTLS del transport y responde `{ connected: true }` |
| `produce` | `{ transportId, kind, rtpParameters }` | Crea `Producer`, responde `{ id }` y difunde `newProducer` en `call-<roomId>` |
| `consume` | `{ transportId, producerId, rtpCapabilities }` | Valida `canConsume`, crea `Consumer` pausado y responde `{ id, producerId, kind, rtpParameters }` |
| `resumeConsumer` | `{ consumerId }` | Reanuda `Consumer` y responde `{ resumed: true }` |
| `leaveCallRoom` | `{ roomId, peerId }` | Remueve peer, libera recursos (y cierra `Router` si queda vacía) y difunde `peerLeftCall` |

### Eventos Server → Client
| Evento | Destino | Payload |
|---|---|---|
| `message` | `<groupId>` | Documento `Message` creado |
| `notification` | `<receiverId>` | Documento `Notification` creado |
| `call-starting` | `<roomId>` | `{ group }` |
| `callRoomJoined` | Caller | `{ rtpCapabilities, peers: [{ peerId, producers: [{ id, kind }] }] }` |
| `newPeerInCall` | `call-<roomId>` | `{ peerId }` |
| `newProducer` | `call-<roomId>` | `{ peerId, producerId, kind }` |
| `peerLeftCall` | `call-<roomId>` | `{ peerId }` |
| `callError` | Caller | `{ message }` |

---

## 3. Flujo de Señalización WebRTC / Mediasoup

```mermaid
sequenceDiagram
    participant C as Client (mediasoup-client)
    participant S as Socket.IO (src/socket.ts)
    participant M as Mediasoup Router / Transport

    C->>S: Connect (auth.token, query.groupIds)
    C->>S: emit("joinCallRoom", { roomId, peerId, group })
    S->>M: getOrCreateRoom() -> router.rtpCapabilities
    S-->>C: emit("callRoomJoined", { rtpCapabilities, peers })

    C->>S: emit("createWebRtcTransport", { roomId, consumer: false })
    S->>M: router.createWebRtcTransport()
    S-->>C: callback({ id, iceParameters, iceCandidates, dtlsParameters })

    C->>S: emit("connectTransport", { transportId, dtlsParameters })
    S->>M: transport.connect()
    S-->>C: callback({ connected: true })

    C->>S: emit("produce", { transportId, kind, rtpParameters })
    S->>M: transport.produce()
    S-->>C: callback({ id: producerId })
    S-->>C: broadcast("newProducer") to call-<roomId>

    C->>S: emit("consume", { transportId, producerId, rtpCapabilities })
    S->>M: transport.consume({ paused: true })
    S-->>C: callback({ id: consumerId, rtpParameters })
    C->>S: emit("resumeConsumer", { consumerId })
    S->>M: consumer.resume()
```
