# 🛡️ Playbook de Hardening Web, VPS Ubuntu y Respaldos Reales

- **Categoría:** Ciberseguridad Práctica, Infraestructura VPS, Backend .NET & Frontend React
- **Tags:** #seguridad #hardening #vps #waf #jwt #backups #mysql #owasp #zorvela
- **Autor / Arquitecto:** Brayan Stid Cortés Lombana (`bscl`)
- **Proyecto Origen:** [[Yanbal Prestige]] (`https://zorvela.tech`, diciembre 2026)
- **Relacionado:** [[00_Centro_de_Mando]], [[Blindaje_Anti_Bots_y_Proteccion_de_Recursos]], [[Seguridad_de_Datos_Habeas_Data_y_Privacidad_Legal]], [[DevOps y CI-CD (GitHub Actions, Azure, Jenkins y Despliegues)]]

---

## 🎯 Propósito de Esta Nota

Consolidar **cómo se implementó y probó capa por capa** toda la arquitectura de seguridad de [[Yanbal Prestige]] (`zorvela.tech` / `api.zorvela.tech`), para reutilizar exactamente el mismo estándar en futuros proyectos web y evitar repetir errores clásicos de aplicaciones generadas con IA (manipulación de `localStorage`, precios o pagos manipulables, respaldos vacíos o públicos, secretos expuestos o VPS con contraseña SSH).

---

## 🏗️ Arquitectura de Defensa en Profundidad

```mermaid
flowchart TD
    User([Cliente / Atacante / Bot]) --> Edge[Capa 1: Vercel Edge\nCSP + HSTS + XFO DENY + nosniff]
    Edge --> VPS[Capa 2: VPS Ubuntu\nUFW 22/80/443 + SSH Key Only + Fail2Ban]
    VPS --> Nginx[Capa 3: Nginx Proxy Reverso\nTLS Let's Encrypt + server_tokens off + HSTS]
    Nginx --> WAF[Capa 4: RequestWafMiddleware .NET\nBloqueo 403 Sondas/Escáneres + 400 SQLi/XSS]
    WAF --> Rate[Capa 5: Rate Limiting Contextual\nAuth / Leads / Upload / Telemetry / Global]
    Rate --> Auth[Capa 6: Auth JWT + Roles + PIN Cifrado\nGET /api/Auth/me al arranque + AES-256-GCM]
    Auth --> Biz[Capa 7: Reglas de Negocio & BD\nPrecios desde BD + Pagos solo Staff + MySQL 127.0.0.1]
    Biz --> Backup[Capa 8: Respaldos Privados .zip\nApp_Data/backups + mysqldump/ADO.NET + Owners Only]
```

---

## 🔐 1. Seguridad en Navegador y Sesiones (`localStorage` / JWT / DOM)

### Error típico evitado
* Confiar en `localStorage` (`yanbal_auth_role`, `isAdmin`) para mostrar rutas protegidas, o poner overlays CSS (`fixed inset-0 z-50`) encima del panel administrativo o de la app durante mantenimiento.
* **Riesgo:** Un atacante edita el rol en DevTools, inventa un string falso como token o elimina el overlay HTML con *Inspeccionar elemento* y opera detrás.

### Cómo se resolvió en ZORVELA
1. **Validación real contra servidor al arrancar (`AuthContext.tsx` + `ProtectedRoute.tsx`):**
   * Al cargar una sesión almacenada con API configurada, exige formato JWT válido (`token.includes('.')` y `exp` vigente) e inicia con `isVerifyingSession = true`.
   * Dispara `GET /api/Auth/me`: si el servidor responde `401` o `403`, ejecuta `logout()` limpiando `yanbal_auth_token`, `yanbal_auth_role`, `yanbal_auth_user`, `yanbal_auth_email` y redirige a `/admin/login`.
   * Mientras `isVerifyingSession` es `true`, `ProtectedRoute` muestra únicamente un spinner de verificación sin montar componentes del panel.
2. **Desmontaje real durante mantenimiento (`useMaintenanceGate.ts` + `App.tsx` + `MaintenanceModeMiddleware.cs`):**
   * Con mantenimiento activo, el layout raíz **no monta** `<Header />`, `<Routes />`, `<Footer />` ni `<CartDrawer />`.
   * En backend, `ExemptPrefixes` usa rutas puntuales (`/api/Auth/login`, `/api/Auth/me`, `/api/Auth/request-pin`, `/api/Auth/reset-password`) en lugar del prefijo amplio `"/api/Auth"`, devolviendo `HTTP 503` en el resto (como `/api/Auth/users` o `/api/Orders`) si no es `Developer`.
3. **Cabeceras de seguridad en `frontend/vercel.json`:**
   * `Content-Security-Policy` explícita (`default-src 'self'`, `connect-src`, `img-src`, `media-src`, `frame-ancestors 'none'`, `object-src 'none'`, `base-uri 'self'`).
   * `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()`.

> [!TIP] Receta rápida en futuros proyectos
> Si vas a validar cambios de `localStorage` por seguridad, **nunca** asumas que borrar o editar un rol no pasa al dashboard: prueba inyectando un JWT falsificado en `localStorage` y verifica en Network que `/api/Auth/me` devuelve `401`, limpia el storage y redirige al login sin renderizar tablas ni KPIs.

---

## 🛡️ 2. WAF Perimetral, Anti-Inyección SQL/XSS y Rate Limiting (`.NET 10`)

### A. Filtro perimetral (`RequestWafMiddleware.cs`)
Implementado antes de los controladores:
1. **Rutas sonda bloqueadas (`403 Forbidden`):** `/.env`, `/.git`, `/wp-login`, `/wp-admin`, `/wp-content`, `/xmlrpc.php`, `/phpmyadmin`, `/pma`, `/admin.php`, `/cgi-bin`, `/etc/passwd`, `/../`, `%2e%2e`.
2. **Escáneres bloqueados (`403 Forbidden`):** `sqlmap`, `nikto`, `wpscan`, `masscan`, `nuclei`, `nmap`, `dirbuster`, `gobuster`, `feroxbuster`, `acunetix`, `nessus`, `hydra`, `zgrab`, `havij`, `arachni`.
3. **Escrituras API sin `User-Agent`:** toda mutación (`POST`, `PUT`, `PATCH`, `DELETE`) hacia `/api/*` sin `User-Agent` recibe `403`.
4. **Inspección de `QueryString` y cuerpo JSON (`400 Bad Request` · `UNSAFE_PAYLOAD`):**
   * Recorre recursivamente strings del query string y del cuerpo JSON (`MaxInspectableJsonBytes = 262_144`), excluyendo únicamente propiedades de contraseña (`password`, `newPassword`, `currentPassword`, `confirmPassword`, `initialPassword`) para no romper contraseñas legítimas con símbolos.
   * Detecta payloads XSS (`<script>`, `<iframe>`, `<svg>`, `javascript:`, manejadores `on*=`) y SQLi (`1 or 1`, `OR 1=1`, `UNION SELECT`, `; DROP/TRUNCATE/DELETE`, `SLEEP(...)`, `information_schema`, `xp_cmdshell`).

### B. Validación estricta de entrada en ambos lados (`ContactValidationHelper.cs` + `formValidators.ts` + `inputHelpers.ts`)
* **Correos reales:** formato RFC estricto, detección de errores de escritura frecuentes (`@gmail.con`, `@hotmal.com`), lista negra de dominios temporales (`yopmail`, `mailinator`, `tempmail`, `10minutemail`, `test.com`) y verificación DNS MX/A en vivo desde backend (UDP puerto `53` hacia `1.1.1.1` / `8.8.8.8` con caché en memoria).
* **Campos numéricos blindados:** cédulas (`5–15` dígitos), NIT con verificación opcional, teléfonos/WhatsApp (`7–15` dígitos o `10` en móvil) y código postal (`6` dígitos). En React, `blockNonNumericKeys` + `sanitizeDigits`/`sanitizePhoneInput`/`sanitizeNitInput` impiden escribir letras desde el teclado.
* **Errores campo a campo:** propagación de `ApiValidationError` (`{ field, fieldErrors, message }`) para marcar el borde rojo (`aria-invalid`), texto debajo del campo afectado y scroll automático al primer error sin cerrar el modal optimísticamente.

### C. Límites por IP (`Program.cs` + `appsettings.json`)
Configurados en `RateLimiting` por ventana de `1 minuto`:
* `GlobalPermitLimit`: `600` (`QueueLimit = 10`, política `GlobalLimiter`)
* `AuthLimiter` (`AuthPermitLimit`): `20` req/min por IP
* `StrictLeadsLimiter` (`LeadsPermitLimit`): `20` req/min por IP
* `StrictUploadLimiter` (`UploadPermitLimit`): `40` req/min por IP
* `TelemetryLimiter` (`TelemetryPermitLimit`): `120` req/min por IP

---

## 💳 3. Integridad de Pedidos, Precios y Recuperación de Clave

### A. Blindaje de pedidos (`OrdersController.cs`)
Caso prevenido (fraude típico de tiendas online): alterar en cliente el precio unitario, mandar cantidad negativa o decimal (`0.1` o `-5`) o inyectar pagos falsos en pedidos web anónimos.
1. **Cantidades estrictas:** `item.Quantity` validado entre `1` y `99`.
2. **Precios y nombres siempre desde BD:** el servidor consulta `_db.Products` activo e ignora precios enviados por el cliente (`UnitPrice = product.Price`, `Subtotal = Math.Round(product.Price * item.Quantity, 2)`).
3. **Bloqueo de pagos en órdenes anónimas:** si `!isAuthenticatedStaff && requestedPayments.Count > 0`, rechaza inmediatamente con `400 Bad Request` (*"Los pagos solo pueden ser registrados por personal autorizado tras verificar el recaudo."*).
4. **Concurrencia e idempotencia:** serializado con `InvoiceLock.WaitAsync`, ejecución reintentable + transacción SQL atómica (`BeginTransactionAsync`) y clave `X-Idempotency-Key`.

### B. Recuperación de contraseña con aprobación humana y cifrado (`AuthService.cs` + `PinCryptoHelper.cs`)
* **Generación:** PIN numérico de `6` dígitos con `RandomNumberGenerator.GetInt32(100_000, 1_000_000)`.
* **Almacenamiento doble seguro en `pines_restablecimiento`:**
  * `PinCode` guardado con hash PBKDF2 (`PasswordHasher.Hash`) para verificación unidireccional.
  * `EncryptedPin` cifrado con **AES-256-GCM** (`PinCryptoHelper.Encrypt`, llave derivada con SHA-256 de `JWT_KEY`, nonce `12B` + tag `16B`) para que solo Administración/Asistente autenticada pueda leer y entregar el código tras aprobarlo.
* **Control de intentos y ciclo:** expira en `30` minutos, exige estado `"approved"` antes de usarse, bloquea automáticamente tras **`MaxPinAttempts = 5`** intentos fallidos (`Status = "locked"`), y al completar el cambio borra `EncryptedPin = null` y marca usados los demás pines.
* **Altas seguras (`UserCredentialsModal.tsx`):** genera clave inicial aleatoria (`generateTemporaryPassword()` usando `crypto.getRandomValues` con formato `Zorvela-XXXNNN`) y botón directo hacia Gmail con remitente oficial (`zorvela2026@gmail.com`).

---

## 💾 4. Respaldos Reales Completos (`.zip`) vs Falsos Respaldos de Solo Estructura

### Fallo descubierto en auditoría
`DbContext.Database.GenerateCreateScript()` generaba únicamente el esquema vacío (`CREATE TABLE`) de ~`13.6 KB` **sin datos reales ni archivos multimedia** en `/uploads/`.

### Arquitectura implementada (`BackupService.cs`, `MySqlSqlExporter.cs`, `DatabaseBackupWorker.cs`, `MaintenanceController.cs`)
1. **Exportador SQL real (`MySqlSqlExporter.cs`):**
   * Ejecuta `mysqldump` (`--single-transaction --routines --triggers --no-tablespaces --default-character-set=utf8mb4`).
   * **Seguridad de credenciales:** pasa la contraseña por variable de entorno hija `psi.Environment["MYSQL_PWD"]` — **nunca** como argumento `--password=...` visible en `ps` o logs de procesos.
   * Si `mysqldump` no existe en entorno local, usa un exportador ADO.NET de respaldo que vuelca estructura y filas reales.
2. **Paquete `.zip` integral y privado (`App_Data/backups` fuera de `wwwroot/`):**
   * `database_full.sql`: DDL + `INSERT INTO` reales de MySQL.
   * `uploads/`: copia íntegra de fotos, catálogos y videos subidos en `wwwroot/uploads`.
   * `architecture_manifest.json`: metadatos, fecha UTC/Colombia, conteos vivos de tablas y mapa de rutas/roles (**con `excludesSecrets: true`**, nunca incluye `.env` ni cadenas de conexión).
3. **Automatización y control de acceso:**
   * `DatabaseBackupWorker` genera copia cada **`24 horas`** y purga copias y telemetría mayores a **`30 días`**.
   * Endpoints `POST /api/Maintenance/backups`, `GET /api/Maintenance/backups/{fileName}` y `GET /api/Maintenance/health-summary` bloqueados exclusivamente con `[Authorize(Roles = AuthRoles.Owners)]` (`Directora` y `Developer`; probado `401` sin sesión y `403` para `Asistente`), validación anti *Path Traversal* (`SafeFileNameRegex` + verificación `Path.GetFullPath`), auditoría `GENERAR_RESPALDO_MANUAL` y descarga segura en UI mediante `Blob` con cabecera `Authorization: Bearer`.

---

## 🖥️ 5. Hardening de VPS Linux (Ubuntu + Nginx + SSH + UFW + Fail2Ban) y GitHub

Configuración aplicada y verificada en `186.242.212.5`:
* **Firewall UFW:** política por defecto restrictiva; únicamente abiertos **`22/tcp`**, **`80/tcp`** y **`443/tcp`** (IPv4 e IPv6). MySQL (`3306`) y las APIs `.NET` (`127.0.0.1:5075` Prod y `127.0.0.1:5076` QA) escuchan solo en loopback local.
* **SSH sin contraseña (`/etc/ssh/sshd_config.d/00-zorvela-hardening.conf`):**
  ```ini
  PasswordAuthentication no
  PermitRootLogin prohibit-password
  KbdInteractiveAuthentication no
  MaxAuthTries 4
  ```
* **Fail2Ban activo con 2 jails:** `sshd` (freno de fuerza bruta SSH) y `nginx-botsearch` (baneo automático de bots buscando rutas vulnerables en Nginx).
* **Nginx:** `server_tokens off;` en `/etc/nginx/nginx.conf`, TLS con Certbot, `add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;`, `client_max_body_size 165M;`.
* **Aislamiento de secretos y código:**
  * Variables de API en `/etc/zorvela/api.env` (`chmod 640`, usuario systemd dedicado `zorvela`), nunca dentro del código ni en Git.
  * Repositorio GitHub configurado como **`PRIVATE`** (`gh repo edit ... --visibility private`), verificando que Vercel conserva despliegue automático por rama (`qa` preview / `main` producción) sin exponer histórico `.git` ni código fuente al público.
  * Workflow `.github/workflows/deploy-vps-api.yml` usa llaves dedicadas en GitHub Secrets (`VPS_SSH_KEY` saneada con `tr -d '\r'`) y handshake directo sin `ssh-keyscan` múltiple.

---

## ✅ Checklist Rápido para Reutilizar en Futuros Proyectos (`bscl`)

- [ ] **Auth & UI:** Verificar sesión contra `/api/Auth/me` al boot; nunca confiar en `localStorage` para permisos ni montar vistas protegidas debajo de overlays CSS.
- [ ] **WAF & Formularios:** Middleware perimetral contra sondas/escáneres/SQLi/XSS + validación simétrica frontend/backend + bloqueo de correos desechables con verificación DNS MX/A.
- [ ] **Lógica Financiera:** Recalcular precios, totales y stock en servidor bajo lock/transacción SQL + rechazar pagos desde rutas anónimas.
- [ ] **Respaldos Reales:** Exportar SQL con datos (`mysqldump` vía `MYSQL_PWD`, no solo `EnsureCreated`/DDL) + carpeta de uploads en `.zip` fuera de `wwwroot/`, protegidos por rol dueño y anti-traversal.
- [ ] **VPS & GitHub:** Repositorio privado, secretos en GitHub Secrets y `/etc/.../*.env` (`chmod 640`), SSH solo con llave criptográfica, UFW (`22/80/443`), `Fail2Ban`, `server_tokens off`, HSTS y CSP estricta.
