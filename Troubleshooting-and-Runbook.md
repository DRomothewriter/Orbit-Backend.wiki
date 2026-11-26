# Troubleshooting and Runbook

Guía rápida de diagnóstico en formato **Síntoma → Causa → Solución** para incidentes frecuentes en desarrollo y producción.

---

## WebRTC y Mediasoup

### Videollamadas conectan señalización pero no hay audio ni video en AWS
- **Síntoma:** `joinCallRoom` y `produce` responden correctamente, pero el stream remoto queda negro/mudo fuera de `localhost`.
- **Causa:** `MEDIASOUP_ANNOUNCED_IP` no está definida (cae a `127.0.0.1`) o el Security Group de EC2 no permite UDP `10000-10100`.
- **Solución:**
  1. Configura `MEDIASOUP_ANNOUNCED_IP=<EC2_ELASTIC_IP>` en `/opt/orbit/.env.production`.
  2. Verifica la regla de entrada `UDP 10000-10100` desde `0.0.0.0/0` en `Orbit-IaC` (`security_groups.tf`).
  3. Reinicia el contenedor: `docker compose -f docker-compose.prod.yml restart backend`.

### Error compilando `mediasoup-worker` en Docker Alpine
- **Síntoma:** Fallo de compilación C++ durante `docker build` por tipos de ancho fijo (`uint32_t`, etc.) o fallo en runtime por librería faltante.
- **Causa:** GCC 15 en Alpine 3.24 requiere incluir `<cstdint>` explícitamente y el stage `runtime` necesita `libstdc++`.
- **Solución:** Mantén en `Dockerfile` `ENV CXXFLAGS="-include cstdint"` en el stage `builder` y `apk add --no-cache libstdc++` en el stage `runtime`.

---

## Base de Datos y Autenticación

### Usuarios o datos "desaparecen" entre entornos
- **Síntoma:** Los documentos insertados no aparecen en la base de datos esperada de MongoDB Atlas.
- **Causa:** `MONGO_URI` omite el nombre de base de datos al final y Mongoose escribe en `/test` por defecto.
- **Solución:** Asegúrate de que `MONGO_URI` incluya explícitamente `/orbit` antes de los parámetros query (`mongodb+srv://.../orbit?retryWrites=true&w=majority`).

### Error `401` o fallo en `POST /auth/google`
- **Síntoma:** Google Sign-In falla con error de validación de token o `audience mismatch`.
- **Causa:** `GOOGLE_CLIENT_ID` en el backend no coincide exactamente con `environment.googleClientId` del frontend.
- **Solución:** Revisa los logs `[Google Auth Error]:` en terminal/Docker y alinea `GOOGLE_CLIENT_ID` con el Client ID de Google Cloud Console.

### Errores CORS en REST o Socket.IO
- **Síntoma:** El navegador bloquea peticiones o el handshake de `/socket.io/` con error CORS.
- **Causa:** El origen del cliente no figura en `FRONTEND_URL` ni en `ALLOWED_ORIGINS` (`src/index.ts`).
- **Solución:** Agrega el dominio exacto (sin `/` final) en `FRONTEND_URL` o en `ALLOWED_ORIGINS` (separado por comas) y reinicia el servicio.

---

## CI/CD y Git

### `ci-dev.yml` rechaza un PR con error de rama origen
- **Síntoma:** El job `Validate Source Branch & TypeScript Build` falla al abrir un PR desde `main` hacia `dev`.
- **Causa:** La política de promoción prohíbe merges directos `main -> dev`.
- **Solución:** Crea una rama intermedia con prefijo permitido (`git checkout -b feature/sync-main origin/main`) y abre el PR hacia `dev`.

### Fallo de OWASP ZAP en `security-main.yml`
- **Síntoma:** El job `dast-owasp-zap` termina con código distinto de `0` o `2`.
- **Causa:** Alguna regla marcada como `FAIL` en `.zap/rules.tsv` (XSS, inyección, path traversal, cookie insegura) se disparó, o `/swagger.json` no respondió en `127.0.0.1:3000`.
- **Solución:** Descarga el artefacto `dast-owasp-zap-xml` (`zap-report.html` / `zap-report.md`) y corrige la vulnerabilidad antes de volver a ejecutar el workflow.
