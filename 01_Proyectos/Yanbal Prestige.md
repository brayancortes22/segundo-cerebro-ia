# 💎 Yanbal Prestige — Plataforma Web & CRM de Gestión de Red

Plataforma empresarial de comercio, gestión de red y fidelización para consultoras, líderes de zona y directoras de belleza Yanbal. Diseñada bajo la filosofía de minimalismo pragmático Ponytail, desacoplamiento estricto anti God-Class y estándares visuales de élite Refero AAA.

---

## 🏛️ Arquitectura del Sistema

```mermaid
graph TD
    Client[Cliente / Navegador Web] -->|HTTP / REST + Bearer JWT| API[.NET 10 Web API - YanbalPrestige.Api]
    
    subgraph Frontend [Frontend SPA - React 19 + TypeScript + Tailwind v4]
        Router[React Router DOM]
        State[Contextos y Hooks Reactivos]
        ReferoTables[Tablas Compactas Refero AAA con Sticky Header]
        ExcelModule[Motor ExcelJS - DataValidation & Carga Masiva]
        CMSMod[CMS Modular - Quiénes Somos / Únete por Rol / Líneas / Banners]
    end

    subgraph Backend [.NET 10 API & Persistencia]
        Controllers[Controladores Skinny REST]
        Services[Capa de Servicios & Casos de Uso]
        DataLayer[EF Core DbContext]
        Security[Rate Limiting + WAF Middleware + JWT Auth]
        DB[(MySQL 8.0 Relacional)]
    end

    Client --- Frontend
    API --- Backend
    Backend --> DB
```

---

## 🚀 Especificaciones Técnicas

| Componente | Tecnología / Versión | Descripción y Responsabilidad |
| :--- | :--- | :--- |
| **Backend API** | .NET 10 (C# LTS) | Web API modular con autenticación JWT, rate limiting perimétrico y EF Core. |
| **Frontend SPA** | React 19 + TypeScript + Vite | Interfaz ultra fluida, Tailwind CSS v4, componentes atómicos `<150` líneas. |
| **Motor de Tablas** | Refero AAA / Tailwind Grid | Tablas de alta densidad con encabezados sticky, paginación reactiva y zero scroll horizontal. |
| **Importación Masiva** | ExcelJS (`.xlsx`) | Generación y lectura de hojas de cálculo con validación de celdas (`DataValidation`), dropdowns y resolución difusa de IDs. |
| **Seguridad & WAF** | Middleware C# | Protección contra bots de mutación (`POST/PUT/DELETE`), honeypots y sanitización. |
| **Ecosistema de Testing** | k6 + WebCheck + Playwright + Unlighthouse | Pruebas de carga extrema (1,000 VUs), ciclo completo (1,601 checks 100%), blindaje perimétrico, E2E y accesibilidad WCAG. |

---

## 👥 Roles en la Red y Jerarquía

1. **Directora:** Gestión centralizada de toda la red, métricas globales de facturación, administración de CMS y catálogo general.
2. **Asistente:** Soporte administrativo a la dirección, altas de red y validación de pedidos.
3. **Líder de Zona:** Supervisión y acompañamiento a su grupo de consultoras, seguimiento de metas y aprobaciones.
4. **Consultora:** Venta por catálogo, cotización rápida SKU para WhatsApp, gestión de clientes particulares y seguimiento de pedidos.

> [!NOTE] **Enfoque Universal e Inclusivo**
> Toda la terminología del sistema (formularios, plantillas Excel y mensajes en pantalla) utiliza referencias universales y neutras para cualquier persona que trabaje en la red de comercialización.

---

## 🌟 Funcionalidades y Módulos Principales

### 1. Catálogo Rápido SKU (Tabla Interactiva Refero AAA)
- Reemplazo de cuadrículas pesadas de tarjetas por una tabla compacta de alta densidad.
- Filtros por categoría (`Todos`, `Tratamiento Facial`, `Maquillaje`, `Perfumes`, etc.).
- Búsqueda reactiva por SKU o nombre de producto.
- Acción de copiado de código SKU con 1 clic al portapapeles.
- Botón **Cotizar** que abre directamente WhatsApp Web/Móvil con mensaje pre-redactado hacia el cliente.
- Paginación integrada de 15 productos por página.

### 2. Carga Masiva de Usuarios con Listas Desplegables en Excel (.xlsx)
- Generación dinámica de plantillas `.xlsx` mediante **ExcelJS**.
- **Data Validation en Celdas:**
  - Dropdown para **Rol en la Red** (`CONSULTORA`, `LIDER_ZONA`, `ASISTENTE`, `DIRECTORA`).
  - Dropdown dinámico con **Líderes Reales** obtenido en vivo desde la base de datos (evita que el usuario deba recordar o digitar códigos técnicos como `usr-3`).
- **Hoja 2 (Directorio):** Glosario de líderes activos con su zona asignada.
- **Mapeador Inteligente:** Si el usuario selecciona el nombre `"Andrea Gómez"`, el parser lo asocia automáticamente al `leaderId` correspondiente.

### 3. CMS Modular y Editor de Contenido
- **¿Quiénes Somos?:** Edición de historia corporativa, tarjeta de valores, escenas de trabajo reales (`AboutWorkShowcase`) y línea de tiempo histórica con hitos agregables y eliminables (`GET/POST /api/Cms/about`).
- **Trabaja con Nosotros (`/unete`, `/unete/consultora`, `/unete/lider`):** Comparativa directa de dos modalidades sin giro 3D y editor completo por rol en `/admin/contenido` (`CmsJoinSection`, `CmsJoinRoleEditor`, `CmsJoinStepsFaqFields`) para modificar insignia, título, descripción, beneficios por línea, explicación detallada, perfil ideal, pasos dinámicos y preguntas frecuentes persistidos en MySQL (`GET/POST /api/Cms/join`).
- **Líneas de Producto:** Administración de colecciones destacadas con selección de productos por dropdown o rotación automática/aleatoria.
- **Navegación Parametrizada:** Pestañas enlazadas directamente por query params (`?tab=lineas`, `?tab=quienes-somos`, `?tab=unete`) para auditoría visual directa.

### 4. QA Visual con Chromium CDP Nativo
- Inspección en vivo mediante el panel integrado de Antigravity (`antigravity-native-browser`).
- Captura de viewports Desktop (1440px) y Mobile (390px).
- Detección y corrección de desbordamientos visuales, solapamientos tipográficos y scrolls infinitos.

### 5. Suite Multi-Herramienta de Testing y Verificación Forense
- **k6 (Grafana Labs):** Pruebas de estrés masivo con hasta 1,000 VUs concurrentes y validación de ciclo completo con 1,601 checks aprobados al 100%.
- **WebCheck:** Auditoría de cabeceras perimétricas (CSP, X-Frame-Options, HSTS, Permissions-Policy) y RFC 9116 (`security.txt`).
- **Scrapling:** Simulación adversarial de scrapers para validar la efectividad de las trampas Honeypot en formularios y mutaciones de red.
- **Playwright:** Pruebas E2E automatizadas con selectores semánticos (`getByRole`) multi-viewport (1440px y 390px).
- **Unlighthouse & TestSprite:** Escaneo global de calidad web (Performance, Accesibilidad WCAG 2.2 AA, SEO) y exploración de user journeys asistida por IA.

---

## 🔗 Enlaces y Repositorios

- **Repositorio Git:** `yanbal-prestige`
- **Estrategia de Ramas:** 3 ramas estrictas (`development` ➔ `qa` ➔ `main`).
- **Documentación Técnica Local:** `yanbal-prestige/docs/BITACORA_QA_VISUAL_Y_OPTIMIZACIONES_2026-11-08.md`.
- **Notas de Conocimiento:**
  - [[QA_Visual_Nativo_Excel_Data_Validation_y_Tablas_Refero|Patrones de QA Visual y Excel DataValidation]].
  - [[Ecosistema_de_Testing_k6_WebCheck_Playwright_y_Unlighthouse|Ecosistema de Testing Forense (k6, WebCheck, Playwright, Unlighthouse)]].

---

## 📝 Bitácora de Desarrollo — 2026-11-26 (Rebranding Zorvela, Campaña C12, Countdown en Vivo y Sync CRUD CMS — *Cambios locales sin commit*)

### 1. Qué fallaba / Qué funcionalidad se añadió
* **Identidad de Marca y Datos Hardcodeados:** Los textos de marca (`Yanbal Prestige`), correo de contacto, logotipo inline y campaña anterior (`Campaña 05`) estaban dispersos en `index.html`, `Header.tsx`, `Footer.tsx`, `ConfigContext.tsx` y `catalogData.ts`. Se ejecutó el rebranding hacia **ZORVELA** (*Tienda Independiente · Productos Yanbal*) con soporte de cartilla digital oficial **Campaña C12 · 2026** (`7 Nov – 4 Dic`).
* **Ausencia de Urgencia Visual de Cierre de Campaña:** No existía un contador en vivo ni control administrativo para mostrar el cierre de campaña. Se creó `CampaignCountdown.tsx` (variantes `compact` para el banner superior del `Header` y `card` para tienda/catálogo) con control de activación y fecha/hora límite (`campaignEndDate`, `campaignCountdownActive`) desde `AdminAnnouncementsView.tsx`.
* **Desincronización de CMS con Backend API:** En `ConfigContext.tsx`, las operaciones de `saveEvent`, `deleteEvent`, `saveHeroSlide`, `toggleHeroSlide`, `deleteHeroSlide`, `saveVideoTip`, `toggleVideoTip`, `deleteVideoTip`, `saveTip`, `toggleTip` y `deleteTip` únicamente mutaban el estado local sin persistir en la API cuando `apiMode` estaba activo, y tampoco hidrataban slides, eventos, video tips y tips al iniciar.

### 2. Decisiones Técnicas Tomadas
* **Centralización Anti-Hardcoding (`brandConfig.ts`):** Se creó `frontend/src/data/brandConfig.ts` con `BRAND_CONFIG` para centralizar nombre, tagline, descripción, logo (`/images/zorvela-logo.jpg`), correo y campaña C12 (`endDate: 2026-12-04T23:59:59-05:00`, `pdfUrl: /catalogos/COL_2026_C12.pdf`).
* **Invalidación Controlada de Caché Local (`useCacheSync`):** Se incrementaron las claves de versión en `ConfigContext.tsx` (`announcements_v3`, `digital_catalog_v2`, `legal_docs_v3`, `footer_config_v2`) para evitar que cachés previas en el navegador sigan mostrando la Campaña 05 o la marca anterior.
* **Modularidad de Componentes:** Se aislaron `BrandLogo.tsx` (51 líneas) y `CampaignCountdown.tsx` (108 líneas), manteniendo archivos pequeños y reutilizables.

### 3. Cambios de Arquitectura y Archivos Clave *(Estado: Working Tree sin commit)*
* **Identidad y Campaña C12:** Nuevos `frontend/src/data/brandConfig.ts`, `frontend/src/components/common/BrandLogo.tsx`, `frontend/public/images/zorvela-logo.jpg`, `frontend/public/catalogos/COL_2026_C12.pdf` y cartillas en `docs/cartillas de productos/`. Actualización de metadatos Open Graph/Twitter en `frontend/index.html`, `Footer.tsx`, `catalogData.ts` y `CmsDigitalCatalogSection.tsx` (`catalogPdfUrl`).
* **Countdown y Tipos:** Nuevo `frontend/src/components/common/CampaignCountdown.tsx`; extensión de `AnnouncementConfig`, `DigitalCatalogConfig` y `OrderSource` (`tienda_web`, `pedido_catalogo`) en `frontend/src/types/index.ts`; integración en `Header.tsx` y `AdminAnnouncementsView.tsx`.
* **Persistencia CMS (`ConfigContext.tsx`):** Carga inicial paralela (`Promise.all`) de productos, hero slides, eventos, video tips y tips desde `api.*`, y cableado bidireccional con `apiMappers` para guardar/alternar/eliminar contenido administrativo.

---

## 📝 Bitácora de Seguridad y UX — 2026-12-04 (Blindaje Mantenimiento Anti DOM-Bypass, Controles Nueva Venta y Visor Multimedia)

### 1. Vulnerabilidad Corregida: Client-Side Overlay Bypass en Modo Mantenimiento
* **Qué fallaba:** `<MaintenanceOverlay />` se renderizaba como `<div>` hermano encima de `<Header />`, `<Routes />`, `<Footer />` y `<CartDrawer />`. Al eliminar ese elemento desde *Inspeccionar (DevTools)* quedaba expuesta e interactiva la plataforma de consultoras detrás; además `ExemptPrefixes` en `MaintenanceModeMiddleware.cs` incluía `"/api/Auth"` completo, eximiendo `/api/Auth/users`, y `AuthContext` podía leer `yanbal_auth_role` de `localStorage` sin confirmar en servidor.
* **Solución aplicada:**
  1. Nuevo hook `frontend/src/hooks/useMaintenanceGate.ts` (sincronización entre pestañas con `BroadcastChannel` + `storage`, espera inicial `isPendingGate` y verificación real de `SUPER_ADMIN` vía `api.verifyMe()` -> `/api/Auth/me`).
  2. Refactor de `App.tsx` y `MaintenanceOverlay.tsx` (`MaintenanceScreen` + `DeveloperMaintenanceBanner`) para **desmontar completamente** `<Header />`, `<Routes />`, `<Footer />` y `<CartDrawer />` durante mantenimiento (dejando `0` elementos ocultos detrás, y en `/admin/login` o `/recuperar-clave` montando únicamente esas dos vistas aisladas).
  3. En `MaintenanceModeMiddleware.cs`, reemplazo de `"/api/Auth"` por rutas explícitas (`login`, `me`, `request-pin`, `reset-password`) bloqueando `/api/Auth/users` y `/api/Orders` con `HTTP 503` para usuarios no `Developer`.
  4. Agregado `MaintenanceModeError` en `api.ts` + filtro en `ConfigContext.tsx` para suprimir toasts/errores falsos durante mantenimiento.

### 2. Fixes de Usabilidad Verificados
* **Nueva Venta (`/consultora/ventas/nueva`):** En `SaleCartTable.tsx`, reemplazada la tabla de 4 columnas recortada por `overflow-hidden` en el panel lateral por tarjetas flex compactas (`-`, cantidad, `+`, subtotal y `Trash2` 100% visibles); `updateQuantity` en `NewSaleView.tsx` elimina la línea al bajar de `1` a `0`; `SaleProductTable.tsx` añade `overflow-x-auto` e insignia `En pedido: N`.
* **Visor en `/eventos` (`MediaViewer.tsx` + `MediaFrame.tsx`):** Renderizado mediante `createPortal(..., document.body)` para escapar al `transform` de `.card-luxury:hover` y ajuste `fit="contain"` para mostrar fotos verticales sin recorte.

---

## 📝 Bitácora Home Cinematográfica 2.5D/3D — 2026-12-10 (Inspiración MotionSites Honey Bee + `cinematic-3d-web`)
* **Diseño y Assets:** Generados recortes RGBA sin fondo mediante flood-fill de frontera (`zorvela-serum-cutout.png`, `petal-orchid-cutout.png`, `petal-marigold-cutout.png`) y fondos bokeh (`hero-bokeh-silk.webp`, `chapter-nocturnal-bokeh.webp`) en la paleta Silk Champagne / Terracota Albaricoque / Espresso Nocturno.
* **Arquitectura Modular (`<150` líneas):**
  * `shaders/goldDustShader.ts` + `scenes/GoldDustScene.ts` + `ThreeErrorBoundary.tsx` (carga `React.lazy`, pausa offscreen, `webglcontextlost`, `.dispose()`).
  * `hooks/useScrollChoreography.ts`, `hooks/usePointerParallax.ts` y `data/homeMotionKeyframes.ts` (interpolación exponencial en arco por capítulos desktop/móvil + respeto estricto de `prefers-reduced-motion`).
  * `ZorvelaStageOverlay.tsx`, `HeroSlider.tsx`, `LineAccordion.tsx` + `BotanicalChapterCard.tsx`, `DigitalCatalogBanner.tsx` (capítulo `05` nocturno) y `VideoSection.tsx` (capítulo `06` Silk con portal modal) integrados al 100 % sin cajas sueltas ni solape del frasco sobre textos o tarjetas.
  * **Carga Global (`loadingBus.ts` + `useGlobalLoading.ts` + `BrandLoaderOverlay.tsx`):** Cortina inicial ZORVELA, barra superior continua en navegación/peticiones y cápsula especular en acciones mutadoras.
* **Arranque Local `.NET 10` + `MySQL80`:** SDK `10.0.405` instalado en `%USERPROFILE%\.dotnet`; `scripts/start-api-local.ps1` y `scripts/start-zorvela-local.ps1` priorizan dicha ruta frente al host global de sistema y ejecutan via `dotnet build` + `dotnet exec ...\YanbalPrestige.Api.dll --urls 'http://localhost:5075'` (evitando fallo `0xC0000142` del apphost `.exe`), lanzable desde `Desktop\Iniciar_ZORVELA.bat`.

---

## 📝 Bitácora Unificación Visual Storefront & Higiene de Alertas — 2026-12-10
* **Qué fallaba / Qué motivó el cambio:**
  1. `BackendStatusBanner.tsx` se renderizaba globalmente en `App.tsx` (incluida portada pública `/` y pantalla de mantenimiento), exponiendo diagnósticos técnicos (*"El servidor (backend) está apagado..."*) al usuario final y sondeando `/health` cada `15s` desde rutas públicas.
  2. Tras rediseñar el Home (`/`) con estética Silk Champagne (`#FAF8F5`) y Espresso Nocturno (`#1E1113`), el resto de rutas públicas conservaban contenedores blancos planos y estética heterogénea.
* **Solución implementada:**
  * **Alcance interno estricto de avisos técnicos (`utils/routeScope.ts` + `BackendStatusBanner.tsx` + `ConfigContext.tsx` + `App.tsx`):** `isOperationalRoute` restringe el banner técnico y el sondeo `/health` a `/admin/*`, `/consultora/*` y `/recuperar-clave`; además, `reportApiError` sustituye `BACKEND_OFFLINE_MESSAGE` por un mensaje amigable cuando el error ocurre fuera de rutas operativas.
  * **Unificación estética tienda pública (`PageAtmosphericHeader.tsx` + vistas y tarjetas):** cabecera reutilizable con variantes `'silk'` y `'nocturnal'` (sin `Three.js` en listas para preservar 60 FPS), actualización de `Header.tsx`, `Footer.tsx`, `CatalogView.tsx`, `CatalogFilters.tsx`, `ProductCard.tsx`, `ProductDetailView.tsx` + componentes PDP, `AboutView.tsx`, `EventsView.tsx`, `TipsView.tsx`, `TipCard.tsx`, `TipDetailView.tsx`, `JoinView.tsx`, `LegalView.tsx` y `NotFoundView.tsx` (eliminando también textos/teléfonos quemados en 404).
* **Verificación:** `npm run build` (`tsc -b && vite build`, `0` errores), `npm run lint` (`oxlint`: `0` errores, `0` warnings nuevos), `.NET 10` API activa en `:5075/health` + `MySQL80` (`57/57` peticiones HTTP `200`) y verificación visual en navegador (`1440px` y móvil `390px`) sin desbordamiento horizontal ni errores de consola.

---

## 📝 Bitácora Proxy LAN & Capítulos Atmosféricos en Storefront — 2026-12-10 *(Promovido a `main` el 2026-12-11 en `e18b167`)*
* **Qué fallaba / Qué se añadió (`18:43–19:02`):**
  1. Al probar la app local desde dispositivos en red Wi-Fi LAN (`host: true`), las peticiones hacia `VITE_API_URL=http://localhost:5075` y URLs de medios `/uploads/...` fallaban al apuntar al `localhost` del dispositivo móvil.
  2. Las vistas secundarias del storefront aún conservaban secciones rígidas sin la cadencia alternada de capítulos Silk/Nocturno ni coreografía de scroll.
* **Decisiones y cambios clave:**
  * **Proxy same-origin en desarrollo (`frontend/vite.config.ts` + `frontend/src/utils/apiBase.ts`):** `vite.config.ts` expone `server.host: true` (`5173`) con proxy de `/api`, `/health` y `/uploads` hacia `http://127.0.0.1:5075`; `apiBase.ts` (`getApiBaseUrl`, `buildApiUrl`, `resolveMediaUrl`) cambia automáticamente a ruta relativa en LAN cuando `VITE_API_URL` apunta a loopback. Integrado en `api.ts`, `telemetryTracker.ts` y `mediaUtils.ts`.
  * **Coreografía del frasco en móvil y tablet (`homeMotionKeyframes.ts` + `ZorvelaStageOverlay.tsx` + `HeroSlider.tsx` + `BotanicalChapterCard.tsx`):** Habilitado el overlay GPU animado en todos los anchos de pantalla (añadiendo `TABLET_POSES` 768–1023 px y `MOBILE_POSES` < 768 px con bolsillos dedicados en `HeroSlider` y `BotanicalChapterCard`, eliminando la imagen estática duplicada en móvil y evitando solapamiento de texto/CTA).
  * **Capítulos atmosféricos modulares y preservación de esencia/CMS (`AtmosphericChapterSection.tsx` + vistas):** Nuevo contenedor reutilizable de capítulos alternando Silk Champagne / Espresso Nocturno con bokeh, pétalos parallax y numerales gigantes (`CatalogConciergeBand.tsx`, `AboutTimelineChapter.tsx`, `EventListCard.tsx` + `eventUtils.ts`), e integrado con `useScrollChoreography` en `CatalogView.tsx`, `AboutView.tsx`, `EventsView.tsx`, `TipsView.tsx`, `TipDetailView.tsx`, `JoinView.tsx`, `LegalView.tsx` y `index.css` (`prefers-reduced-motion` y `:focus-visible`, reemplazando `transition: all` en `.card-luxury`). **Intactos:** todos los campos técnicos del backend en `/producto/:id`, `CartDrawer`/`OrderCheckoutModal`, CMS dinámico (`MediaGallery`, `footerConfig` para WhatsApp/correo) y rutas `/admin/*` / `/consultora/*`.
* **Verificación:**
  * `npm run build` (`tsc -b && vite build`): `2276` módulos transformados, construido en `2.76s` (`0` errores).
  * `npm run lint` (`oxlint` sobre `224` archivos, `116` reglas): `0` errores (`12` warnings preexistentes, `0` warnings en archivos creados/editados).
  * Inspección viva vía Chrome DevTools sobre `http://192.168.100.14:5173/` (`1440x900` escritorio, `768x1024` tablet y `390x844` móvil): animación activa del frasco única en pantalla (`totalBottles: 1`, `left` de `50%` en Hero a `68.75%` con `rotateZ(9.29deg)` al hacer scroll), `/quienes-somos`, `/eventos` y `/producto/prod-1795830619051` con todos los campos backend activos, `0` errores de consola y `overflowX: false`.

---

## 📝 Bitácora Tema Dual Claro/Oscuro, Detalles Móviles Florales & Escenas Reales CMS — 2026-12-10 *(Promovido a `main` el 2026-12-11 en `e18b167`)*
* **Qué fallaba / Qué motivó el cambio:**
  1. En celulares con Modo Oscuro del sistema operativo, Chrome/Samsung Internet aplicaban *Auto-Dark / Force Dark* invirtiendo fondos claros a negro `#000000` roto al faltar `<meta name="color-scheme">` y tokens oscuros propios.
  2. En móvil y tablet se perdían detalles editoriales (`hidden lg:block` / `hidden md:block` en pétalos botánicos y numerales de capítulo) y faltaba buscador rápido en `<xl`.
  3. Las páginas interiores necesitaban detalles florales femeninos y un acompañante de scroll contextual como el Home, y `/quienes-somos` solo mostraba 3 avatares sin escenas de trabajo reales editables desde el CMS.
* **Solución implementada:**
  * **Tema Dual Claro/Oscuro Automático + Manual (`index.html`, `index.css`, `ThemeContext.tsx`, `useTheme.ts`, `ThemeToggleButton.tsx`, `Header.tsx`, `BrandLogo.tsx`, `App.tsx`):** `<meta name="color-scheme" content="light dark">` + CSS `@custom-variant dark` con paleta *Silk Champagne Claro* (`#FAF8F5`) y *Espresso Nocturno Oscuro* (`#140C0E`/`#1E1113`), detección automática vía `prefers-color-scheme`, botón manual Sol/Luna en barra superior y menú móvil (más retorno a `Auto`) y resguardo automático a papel claro en rutas internas de tablas ERP (`/admin/*` salvo login y `/consultora/*`).
  * **Detalles móviles, flores botánicas y movimiento contextual (`floral-camellia-cutout.png`, `FloralAmbientLayer.tsx`, `ScrollContextStage.tsx`):** Desbloqueados pétalos, flores camelia/orquídea y numerales `01..05` en móvil y tablet (`PageAtmosphericHeader.tsx`, `AtmosphericChapterSection.tsx`, `HeroSlider.tsx`, `DigitalCatalogBanner.tsx`, `VideoSection.tsx`); buscador móvil rápido en `Header.tsx` y medallón contextual sincronizado al scroll (`ScrollContextStage`) en `AboutView`, `CatalogView`, `EventsView`, `TipsView` y `JoinView`; eliminados enlaces WhatsApp quemados restantes en `TipsView`, `TipDetailView` y `ProductPurchaseBox`.
  * **Escenas reales en "Quiénes Somos" persistidas en MySQL (`AboutWorkShowcase.tsx`, `aboutScenes.ts`, `CmsAboutScenesEditor.tsx`, `CmsAboutSection.tsx`, `ConfigContext.tsx`, `SiteSectionConfig.cs`, `CmsController.cs`):** Nueva tabla idempotente `configuracion_secciones` + `GET/POST /api/Cms/about` (validado contra URLs inseguras y auditado en `GUARDAR_QUIENES_SOMOS`), permitiendo a administración subir fotos reales de demostración, entrega y comunidad desde celular/PC y reflejarlas en cualquier dispositivo.
* **Verificación posterior al último cambio:**
  * Backend `dotnet build -p:EnableSixLabors=false`: `0` errores, `0` warnings; `http://localhost:5075/api/Cms/about` respondió HTTP `200 OK` en vivo sobre MySQL.
  * Frontend `npm run build` (`tsc -b && vite build`): `2285` módulos transformados en `2.04s` (`0` errores).
  * Lint `npm run lint` (`oxlint`, `233` archivos, `116` reglas): `0` errores (`12` warnings preexistentes, `0` warnings en archivos nuevos/editados).
  * Chrome DevTools (`http://192.168.100.14:5173/`): móvil `390x844` (Oscuro auto `rgb(20, 12, 14)` y Claro manual `rgb(250, 248, 245)`), escritorio `1440x900` Oscuro, `overflowX: false`, `brokenImgs: []`, camelia + pétalos visibles y consola sin errores ni advertencias.

---

## 📝 Bitácora Logo Vectorial ZORVELA, Modal de Notificaciones y Reactivación de Campaña Extendida — 2026-12-10 *(Promovido a `main` el 2026-12-11 en `e18b167`)*
* **Qué fallaba / Qué motivó el cambio:**
  1. `BrandLogo.tsx` y `BrandLoaderOverlay.tsx` usaban `/images/zorvela-logo.jpg` dentro de cajas blancas/oscuras visibles sobre fondos *Espresso Nocturno* y la cortina de carga.
  2. `NotificationBell.tsx` abría un desplegable `absolute` que se recortaba o quedaba oculto en pantallas móviles (`390 px`).
  3. Al extender la fecha de cierre de una campaña ya vencida desde `Anuncios & Zonas`, los productos temporales previamente pausados al vencimiento permanecían inactivos en BD (`IsActive = false`) y no se sincronizaba el inventario ni el conteo en React/Header.
* **Solución implementada:**
  * **Identidad Vectorial Transparente (`BrandLogo.tsx`, `zorvela-logo.svg`, `BrandLoaderOverlay.tsx`, `brandConfig.ts`, `index.html`):** Nuevo emblema SVG transparente fiel al monograma doble trazo `ZZ` con acento oro-terracota y tipografía geométrica `ZORVELA` adaptable automáticamente a Claro/Oscuro (con modo `iconOnly` dentro del anillo giratorio de carga sin fondo blanco).
  * **Modal Móvil de Alertas (`NotificationBell.tsx`):** Reemplazado el popover por un modal responsivo vía `createPortal` centrado en escritorio y tipo *bottom-sheet* en móvil (`Esc`, cierre táctil, `Leer todas` y lectura íntegra de cada alerta).
  * **Reactivación de Campaña Extendida (`CampaignLifecycleHelper.cs`, `CampaignsController.cs`, `Campaign.cs`, `CampaignFormModal.tsx`, `AdminCampaignsTableSection.tsx`, `ConfigContext.tsx`, `types/index.ts`):** Al ampliar/reactivar una campaña vencida hacia una fecha futura (y reconciliando campañas ya extendidas con alerta previa `"campana_vencida"` pendiente via `ReconcileExtendedCampaignsAsync`), se reactivan sus productos de temporada con stock disponible, se genera la notificación `"campana_reactivada"`, se muestra casilla explícita en el modal y se refrescan productos y reloj regresivo en vivo.
* **Verificación:**
  * Backend `dotnet build -p:EnableSixLabors=false`: `0` errores, `0` advertencias; arranque local en `:5075` reconcilió automáticamente `camp-c12-2026` (vigente hasta `2027-01-01`), pasando el catálogo activo de `2` a `423` productos en vivo (`421` productos de temporada reactivados) con alerta registrada en `GET/UI`.
  * Frontend `npm run build` (`2285` módulos en `2.42s`, `BUILD_EXIT:0`) + `npm run lint` (`oxlint`: `0` errores en `233` archivos, `12` warnings preexistentes / `0` nuevos).
  * Chrome DevTools en móvil `390x844` (Claro y Oscuro) sobre `/`, `/admin/login` y `/admin`: logo SVG limpio en barra superior y pie oscuro, modal de notificaciones legible en móvil y `0` errores/advertencias de consola.

---

## 📝 Bitácora Barra Fija Superior, Rediseño CartDrawer & CSP Producción — 2026-12-11
* **Qué fallaba / Qué motivó el cambio:**
  1. El cintillo de anuncio/cuenta regresiva (`<aside>`) de `Header.tsx` hacía scroll fuera de vista mientras `<header>` quedaba fijado con `sticky top-0`.
  2. `CartDrawer.tsx` conservaba tarjetas planas con contraste básico y hueco vertical vacío en modo oscuro sin indicador de progreso hacia envío gratis.
  3. `frontend/vercel.json` requería permiso `blob:` en `img-src`/`media-src` para vistas previas locales antes de promover cambios a producción (`development -> qa -> main`).
* **Solución implementada:**
  * **Barra combinada sticky (`Header.tsx`, `AdminNav.tsx`, `ConsultantNav.tsx`, `ToastProvider.tsx`):** envueltos `<aside>` y `<header>` en un único contenedor `sticky top-0 z-40` con medición por `ResizeObserver` hacia la variable CSS `--site-sticky-offset` (`124px` en escritorio), evitando solapes sobre barras secundarias y toasts.
  * **Carrito Boutique (`CartDrawer.tsx`, `CartItemRow.tsx`, `brandConfig.ts`, `ProductPurchaseBox.tsx`):** añadido `BRAND_CONFIG.freeShippingThreshold` (`150000`), barra animada de progreso hacia envío gratis, tarjetas modulares con pill `#SKU`, campo rápido de variante/nota, selector numérico `tabular-nums`, resumen estructurado, CTA en vacío hacia `/catalogo` y soporte `Esc`, conservando intactos `PromoConditionBanner` y `OrderCheckoutModal`.
  * **CSP Producción (`frontend/vercel.json`):** agregado `blob:` a `img-src` y regla `media-src 'self' blob: data:;`.
* **Verificación:**
  * `npm run build` (`tsc -b && vite build`): `2286` módulos transformados en `1.87s` (`0` errores) + `npm run lint` (`oxlint`: `0` errores en `234` archivos, `12` warnings preexistentes).
  * Chrome DevTools sobre `http://localhost:5173/producto/campc122026-2187` (`1440x900` y estrecho/móvil): scroll fijó `<aside>` en `top: 0px` (`42px`/`44px` de alto) + `<header>` en `top: 42px`/`44px`, `CartDrawer` verificado en Oscuro y Claro con progreso `51% -> 100%` y `0` errores en consola.

---

## 📝 Bitácora Metamorfosis Multi-Producto al Hacer Scroll en Inicio — 2026-12-11
* **Motivación:** Mostrar en portada que ZORVELA / Yanbal abarca distintas líneas comerciales y no un único frasco, transformando dinámicamente el elemento flotante del Inicio conforme avanza la lectura de cada capítulo (`Hero` Sérum ➔ `Total Block` Protector Solar ➔ `Sentiva` Crema Facial ➔ `Ccori` Perfume Joya ➔ `Joyería` Filigrana Oro 24K, con respaldo `maquillaje` para líneas CMS).
* **Implementación técnica:**
  * **Recortes RGBA sin fondo (`frontend/public/images/home/`):** generados y recortados por flood-fill + limpieza selectiva de filigrana interna (`>= 45 px`) sin halos sobre fondo oscuro: `solar-spf-cutout.png`, `crema-sentiva-cutout.png`, `perfume-ccori-cutout.png`, `joyeria-oro-cutout.png` y `labial-luxe-cutout.png`.
  * **Arquitectura dinámica por `categoryFilter`:** [homeStageSubjects.ts](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/data/homeStageSubjects.ts), atributos `data-stage-category` en `HeroSlider.tsx`, `BotanicalChapterCard.tsx`, `DigitalCatalogBanner.tsx` y `VideoSection.tsx`, lectura en [useScrollChoreography.ts](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/hooks/useScrollChoreography.ts) y transición compositor GPU 3D `syncMorphLayers` a 60 FPS (respetando `prefers-reduced-motion`) en [ZorvelaStageOverlay.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/home/ZorvelaStageOverlay.tsx).
* **Verificación posterior al último cambio:**
  * `tsc -b && vite build`: `2287` módulos transformados en `18.63s`, exit `0`; `oxlint`: `0` errores en `235` archivos (`12` warnings preexistentes, `0` nuevos).
  * Chrome DevTools sobre `http://localhost:5173/` (`1440×900` Oscuro y móvil Claro `390×844`): precarga completa (`naturalW > 0` en los 6 recortes RGBA), transición verificada cuadro a cuadro (`zorvela-serum-cutout` ➔ `solar-spf-cutout` ➔ `crema-sentiva-cutout` ➔ `perfume-ccori-cutout` ➔ `joyeria-oro-cutout`), `overflowX: false` y cero errores JS en consola (solo `503` esperado de API local mientras `MySQL80` permanezca detenido).

---

## 📝 Bitácora Optimización Fluidez Móvil en Inicio (Cero Reflows & WebP RGBA) — 2026-12-11
* **Causa raíz identificada:** En móviles (`390×844` / touch), `ZorvelaStageOverlay.tsx` animaba `left/top` en `%` (reflow por cuadro), aplicaba `filter: blur(...)` dinámico + 6 divs `blur-3xl` + `drop-shadow` por píxel; `useScrollChoreography.ts` intercalaba `getBoundingClientRect()` y `transform` en `scroll` (*layout thrashing*); `GoldDustScene.ts` corría `720` partículas a `dpr <= 1.75` sin tope de FPS y reconstruía canvas ante saltos de barra móvil `vh`; e `index.css` mantenía ~14 cápsulas `backdrop-filter: blur(20px+)` encima del WebGL con cutouts PNG (`4.28 MB`).
* **Cambios aplicados:**
  * **Activos WebP RGBA (`frontend/public/images/home/*.webp`):** los 9 recortes del escenario y pétalos reducidos a `<= 680 px` / `<= 540 px` en WebP RGBA (`4284 KB ➔ 371 KB`, `-91.3%`).
  * **Compositor GPU puro (`ZorvelaStageOverlay.tsx`, `homeStageSubjects.ts`):** posicionamiento únicamente por `translate3d(xPx, yPx, 0)`, caché de viewport insensible a cambios `< 120 px` en barra URL móvil, 1 aura `radial-gradient(closest-side, ...)` sin CSS `blur`, `visibility: hidden` en capas inactivas, cero `filter: blur()` / `drop-shadow` en móvil y pausa automática por `visibilitychange`.
  * **Scroll sin Thrashing y Presupuesto WebGL Móvil (`useScrollChoreography.ts`, `GoldDustScene.ts`, `goldDustShader.ts`):** lectura/escritura agrupada vía `requestAnimationFrame` sin parallax extra en touch móvil; `dpr=1`, `200` partículas, `uPointCap=14` y tope `~30 FPS` (`32 ms`) en móvil táctil.
  * **Estabilidad Visual Móvil (`index.css`, `HeroSlider.tsx`, `BotanicalChapterCard.tsx`, `DigitalCatalogBanner.tsx`, `FloralAmbientLayer.tsx`, `VideoSection.tsx`):** alturas `svh` en lugar de `vh`, supresión del duplicado floral/blur en `HeroSlider` móvil y reemplazo de `backdrop-filter` costoso bajo `@media (max-width: 767px)`.
* **Verificación:**
  * `tsc -b && vite build`: `2287` módulos en `3.39s` (exit `0`) + `oxlint`: `0` errores en `235` archivos (`12` warnings preexistentes).
  * Chrome DevTools bajo emulación móvil (`390×844`, `touch`, `cpuThrottlingRate: 4`) en `http://localhost:5173/`: scroll continuo registró `avgDeltaMs: 6.8 ms`, `maxFrameMs: 30.2 ms`, **`longFramesOver50ms: 0`**, `CLS: 0.00`, `canvas` `390×844`, `overflowX: false` y aura `closest-side` suave sin borde circular.
* **Promoción de Ramas (`2026-12-11`):** Flujo completo `development` ➔ `qa` ➔ `main` ejecutado para las tres entregas del día:
  * **Diseño Silk/Nocturno, Logo SVG, Escenas CMS, Reactivación C12, Nav Sticky & CartDrawer:** `b0e5087` (`development`) ➔ `4638b72` (`qa`) ➔ `e18b167` (`main`).
  * **Metamorfosis Multi-Producto RGBA 60 FPS:** `2331371` (`development`) ➔ `25489c4` (`qa`) ➔ `3e726e0` (`main`).
  * **Optimización Fluidez Móvil WebP RGBA y Compositor GPU:** `c11948f` (`development`) ➔ `0767d23` (`qa`) ➔ `a95a29e` (`main`).

---

## 📝 Bitácora Responsive Global (`320px–1440px`) y Subpáginas `/unete/consultora` y `/unete/lider` — 2026-12-12
* **Problemas detectados:**
  1. En viewports `lg` (`1024px–1279px`), el logo `<BrandLogo />` permitía compresión (`min-w-0`) y mostraba la bajada larga junto al `<nav>` horizontal de 6 enlaces y el botón `<ThemeToggleButton />` completo, apilando el texto `"TIENDA INDEPENDIENTE PRODUCTOS YANBAL"` detrás de `"Inicio"` / `"Catálogo"`.
  2. `.hero-line-mask` usaba `overflow: hidden` combinado con tamaños fijos (`lg:text-[3.5rem]`), recortando palabras largas en una línea (`"ULTRAPROTECCIÓN"` ➔ `"ULTRAPROTECC"`).
  3. Las tarjetas de `/unete` giraban en 3D (`rotate-y-180`) ocultando información en lugar de navegar a subpáginas informativas completas con su formulario; además `.stage-reveal` en `useScrollChoreography.ts` (`threshold: 0.14`) podía dejar bloques altos o destinos de scroll (`#postularme`) invisibles en móvil al arranque o salto directo.
* **Cambios aplicados:**
  * **Header y Tipografía Responsive:** [BrandLogo.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/common/BrandLogo.tsx) (`shrink-0`, altura escalada y bajada oculta en `lg` hasta `xl`), [ThemeToggleButton.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/common/ThemeToggleButton.tsx) (`compactAtLg`), [Header.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/common/Header.tsx), [AdminNav.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/admin/AdminNav.tsx) (`flex-wrap`), [index.css](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/index.css) (`.hero-line-mask { overflow: visible }`), `HeroSlider.tsx`, `PageAtmosphericHeader.tsx`, `BotanicalChapterCard.tsx` y `DigitalCatalogBanner.tsx` con escalado fluido `clamp(...)`.
  * **Subpáginas de Trabaja con nosotros:** [JoinRoleCard.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/join/JoinRoleCard.tsx) y [JoinFlipCards.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/join/JoinFlipCards.tsx) sin giro 3D enlazando directo a `/unete/consultora` y `/unete/lider` (`redirect` de `/unete/directora` en `App.tsx`); nueva vista [JoinRoleDetailView.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/views/JoinRoleDetailView.tsx) + [joinRoleGuides.ts](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/data/joinRoleGuides.ts) integrando beneficios CMS dinámicos, pasos, preguntas frecuentes y `<JoinForm key={roleKey} />` con soporte `dark:`; ajuste en [useScrollChoreography.ts](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/hooks/useScrollChoreography.ts) (`threshold: 0.01`, `rootMargin: '80px 0px 100px 0px'`) y eliminación de `.stage-reveal` en los bloques principales de `JoinRoleDetailView.tsx`.
* **Verificación:**
  * `tsc.cmd -b && vite.cmd build && oxlint.cmd`: `TSC:0 BUILD:0 LINT:0`, `2289` módulos compilados en `7.32s`; `oxlint` con `0` errores y `12` avisos preexistentes en `237` archivos (`0` avisos nuevos).
  * Chrome DevTools en `http://localhost:5173/`: `320×640`, `360×800`, `390×844`, `640×800`, `768×1024`, `980×720`, `1024×768` (`gapLogoToNav: 91px`, `gapNavToActions: 91px`, `navHeight: 28px`, `"ULTRAPROTECCIÓN TOTAL"` sin recorte), `1280×800` y `1440×900` con `overflowX: false`; flujo `/unete` ➔ `/unete/consultora` y `/unete/lider` verificado en Claro/Oscuro (Desktop `1440×900` y Móvil `390×844`) con preselección de rol (`consultora` / `directora`) y sección de explicación visible al instante tras la corrección de scroll reveal.
  * *Nota local observada durante QA:* El proceso local `.NET` (`5075`) estaba colgado porque `MySQL80` no estaba escuchando en `3306`, provocando errores `503` y espera inicial en `/api/Maintenance/status` al recargar offline. Promovido en el ciclo completo del día junto con la entrega de CMS editable.

---

## 📝 Bitácora Edición Total en CMS + Persistencia MySQL de `Trabaja con nosotros` (`/api/Cms/join`) — 2026-12-12
* **Motivación / Vacíos corregidos:**
  1. Los textos nuevos de `/unete/consultora` y `/unete/lider` (`whatIsTitle`, párrafos de explicación, perfil ideal, pasos `01..04` y FAQs) vivían estáticos en `joinRoleGuides.ts` sin editor en `/admin/contenido`.
  2. `joinContent` en [ConfigContext.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/context/ConfigContext.tsx) solo persistía en `localStorage` (`join_content_v1`) sin respaldo en MySQL.
* **Cambios aplicados:**
  * **Backend (`GET/POST /api/Cms/join`):** [CmsController.cs](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/backend/YanbalPrestige.Api/Controllers/CmsController.cs) (`188` líneas) reutiliza `SiteSectionConfig` (`configuracion_secciones`, clave `"join"`) mediante `GetSiteSectionResultAsync` y `SaveSiteSectionResultAsync` compartidos con `/about` + auditoría `GUARDAR_TRABAJA_CON_NOSOTROS`.
  * **Contratos, API y Resolver:** [index.ts](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/types/index.ts), [joinRoleGuides.ts](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/data/joinRoleGuides.ts) (`resolveJoinRoleGuide`, `extractGuideContent`), [api.ts](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/services/api.ts) (`getJoinSection`, `saveJoinSection`), [ConfigContext.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/context/ConfigContext.tsx) y [JoinRoleDetailView.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/views/JoinRoleDetailView.tsx).
  * **CMS Modular (`/admin/contenido`):** [CmsJoinSection.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/admin/cms/CmsJoinSection.tsx) (`170` líneas con pestañas Cabecera / Consultora / Directora), [CmsJoinRoleEditor.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/admin/cms/CmsJoinRoleEditor.tsx) (`169` líneas), [CmsJoinStepsFaqFields.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/admin/cms/CmsJoinStepsFaqFields.tsx) (`169` líneas) y [joinCmsDraft.ts](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/admin/cms/joinCmsDraft.ts) (`45` líneas).
* **Verificación posterior al último cambio:**
  * Backend `dotnet build --no-restore -o bin\VerifyBuild` (aislado por bloqueo de proceso local `.NET 5384`): `Compilación correcta. 0 Advertencia(s), 0 Errores` (`7.97s`, carpeta temporal eliminada).
  * Frontend `tsc.cmd -b && vite.cmd build && oxlint.cmd`: `2292` módulos en `2.24s` (exit `0`), `oxlint` `0` errores y `12` avisos preexistentes en `240` archivos (`193ms`).
  * Prueba Node `--experimental-strip-types` sobre `resolveJoinRoleGuide`: `CMS_RESOLVER_OK { cSteps: 1, cFaqs: 1, lSteps: 4, lFaqs: 3 }`.
  * Chrome DevTools en `/unete/consultora` (`1440×900` Claro): `overflowX: false`, renderizado dinámico de explicación, beneficios, pasos y FAQs verificado sin errores JS.
* **Promoción a Producción y Verificación en Vivo (`2026-12-12`):**
  * **Flujo 3 Ramas (`git merge --no-ff`):** `49a59aa` (`development`) ➔ `3113aca` (`qa`) ➔ `60156cf` (`main`), cerrando el área de trabajo de regreso en `development`.
  * **Despliegue Vercel (`https://yanbal-prestige-9g5o.vercel.app`):** Verificado bundle en vivo `index-BS8kGM5x.js` / `index-Bpd-iyNy.css` con rutas `/unete/consultora`, `/api/Cms/join` y `HTTP 200` tras el push a `main`.

---

## 📝 Bitácora Despliegue Full-Stack en Producción (`zorvela.tech` + VPS Ubuntu `.NET 10` + MySQL 8.4) — 2026-12-16
* **Infraestructura provisionada:**
  * **VPS Hostinger (`Ubuntu 26.04.1 LTS`, `186.242.212.5`):** Instalación de `.NET 10.0.16` ASP.NET Core Runtime, `MySQL 8.4.13`, `Nginx 1.28.3`, `UFW` (`22/80/443`) y certificado HTTPS automático con `Certbot` para **`https://api.zorvela.tech`** (`client_max_body_size 165M;`).
  * **Servicio Systemd (`zorvela-api.service`):** Ejecuta bajo usuario dedicado `zorvela` con variables aisladas en `/etc/zorvela/api.env` (`chmod 640`, nunca en Git) y escucha en `127.0.0.1:5075` tras `UseForwardedHeaders`.
  * **Dominio y Vercel (`yanbal-prestige-9g5o`):** Variable `VITE_API_URL=https://api.zorvela.tech` configurada en producción/preview, dominios **`zorvela.tech`** y **`www.zorvela.tech`** vinculados en Vercel/DNS y CSP actualizado en `vercel.json` (`connect-src`, `img-src`, `media-src`).
* **Modo Base Limpia + Correcciones Reales:**
  * **`DbInitializer.cs` (`SEED_DEMO_DATA=false`):** En producción inicializa exclusivamente tablas 3NF, fila de mantenimiento (`id=1`), las 8 categorías oficiales y **únicamente** la cuenta de soporte/desarrollo (`SUPPORT_EMAIL`), sin usuarios ni catálogo demo precargados.
  * **Bug corregido en `SchemaMigrator.cs`:** Al crear `configuracion_mantenimiento` con `EnsureCreated()`, `INSERT IGNORE` sin `actualizado_en` dejaba `'0000-00-00 00:00:00'` provocando `MySqlConversionException` (500) en el middleware; se corrigió usando `UTC_TIMESTAMP(6)` + saneamiento de fechas cero.
  * **Alta de usuarios y sincronización vacía en frontend:** `ConfigContext.tsx` e `VideoSection.tsx` ahora sincronizan arreglos vacíos reales desde MySQL sin fantasmas locales en `apiMode`; `UserForm.tsx` + `apiMappers.ts` permiten asignar contraseña inicial al crear integrantes desde `/admin/usuarios`.
  * **Carrito en Modo Oscuro, Meta Preview WhatsApp y Auto-Deploy CI/CD al VPS:**
    * Corregido contraste de lectura/escritura en `OrderCheckoutModal.tsx`, `CheckoutZoneSelector.tsx`, `PostalCodeField.tsx` y `PromoConditionBanner.tsx` en modo Claro y Espresso Nocturno.
    * Generada portada `1200×630` [zorvela-og.jpg](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/public/images/zorvela-og.jpg) (`135 KB`) y configurados meta tags Open Graph / Twitter absolutos en [index.html](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/index.html) para vista previa rica en WhatsApp (`https://zorvela.tech/`).
    * Creado [.github/workflows/deploy-vps-api.yml](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/.github/workflows/deploy-vps-api.yml) con llave SSH dedicada en GitHub Secrets (`VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`) para actualizar el VPS automáticamente tras cada merge a `main`.

---

## 📝 Bitácora Entorno QA Aislado (`qa.zorvela.tech`), SEO Google y Validación Visual Campo a Campo — 2026-12-16
* **Entorno QA sin afectar producción:**
  * Subdominio Vercel `https://qa.zorvela.tech` vinculado a la rama `qa` con `VITE_API_URL=https://api-qa.zorvela.tech` exclusivo para entorno `preview` (manteniendo `https://api.zorvela.tech` aislado en `production`).
  * Servicio paralelo `zorvela-api-qa.service` en VPS (`127.0.0.1:5076`, Nginx + Let's Encrypt SSL `https://api-qa.zorvela.tech`) sobre base MySQL aislada `yanbal_qa` (`SEED_DEMO_DATA=true`) y autodespliegue parametrizado en [.github/workflows/deploy-vps-api.yml](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/.github/workflows/deploy-vps-api.yml) para ramas `qa` y `main`; CORS actualizado en [Program.cs](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/backend/YanbalPrestige.Api/Program.cs) para `https://qa.zorvela.tech` y URLs preview Vercel en Staging.
* **SEO / Google Search (`robots.txt`, `sitemap.xml`, `SeoHead.tsx`):**
  * Creados [robots.txt](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/public/robots.txt) y [sitemap.xml](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/public/sitemap.xml) con exclusión explícita del rewrite SPA en [vercel.json](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/vercel.json) (`Content-Type` correcto) y gestor dinámico [SeoHead.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/common/SeoHead.tsx) que marca `noindex, nofollow` en rutas privadas y entorno `qa.zorvela.tech`.
* **Validación Campo por Campo + Propagación `ApiValidationError`:**
  * Backend `.NET 10` (`ProductValidationHelper.cs`, `AuthController.cs`, `CatalogController.cs`, `CrmController.cs`, `CampaignsController.cs`, `ZonesController.cs`, `TipsController.cs`, `CmsController.cs`, `LeadsController.cs`, `OrdersController.cs`) devuelve `{ field, fieldErrors, message }` manteniendo compatibilidad retroactiva.
  * Frontend (`formFieldErrors.ts`, `FieldError.tsx`, `api.ts`, `ConfigContext.tsx`): migración de promesas reales (`throwError: true`) para no cerrar formularios optimísticamente antes de confirmar en servidor, `noValidate`, borde rojo (`aria-invalid`), mensaje inline debajo de cada campo y scroll/foco automático al primer campo inválido en CRM Clientas (`ConsultantClientsView`/`ClientForm`), Nueva Venta, Abonos, Carrito Checkout, Únete, Login, Recuperar Clave, Usuarios, Catálogo, Campañas, Zonas, Anuncios, Eventos, Tips y CMS.

---

## 📝 Bitácora Sincronización Nocturna — 2026-12-16 (Hardening Handshake SSH en Auto-Deploy VPS & Evidencia QA)

### 1. Qué fallaba / Qué funcionalidad se añadió
* **Timeout en Auto-Deploy CI/CD al VPS (`c0a9ba1` ➔ `6115330`):** El workflow [.github/workflows/deploy-vps-api.yml](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/.github/workflows/deploy-vps-api.yml) ejecutaba `ssh-keyscan -H "$VPS_HOST"` antes de `scp` y `ssh`, generando múltiples conexiones consecutivas que provocaban *timeouts* en el handshake SSH hacia el VPS, además de riesgo de caracteres `\r` (CRLF) en el secreto `VPS_SSH_KEY`.
* **Evidencia Visual QA de Validación de Formularios:** Generadas y actualizadas las capturas de verificación en `.qa/shots/` (`qa_form_validation_unete.png`, `qa_form_validation_clienta.png`, `qa_form_validation_producto.png`, `qa_form_validation_checkout_dark.png`, `qa_form_validation_checkout_mobile.png`, `checkout_dark_fixed.png`) sobre el comportamiento de errores campo a campo.

### 2. Decisiones Técnicas Tomadas
* **Handshake SSH Unificado sin `ssh-keyscan`:** Se eliminó la llamada previa `ssh-keyscan`, se saneó `VPS_SSH_KEY` con `tr -d '\r'` al escribir `~/.ssh/vps_deploy_key` y se centralizaron las banderas `SSH_OPTS="-i ~/.ssh/vps_deploy_key -o BatchMode=yes -o ConnectTimeout=15 -o StrictHostKeyChecking=accept-new -o IdentitiesOnly=yes"` reutilizadas tanto en `scp` como en `ssh`.

### 3. Cambios de Arquitectura y Commits Clave
* **Commits adicionales de cierre (`2026-12-16 18:34`, últimas 24h):**
  * `c0a9ba1` (`development`): `fix(ci): avoid multi-connection ssh-keyscan timeout on VPS auto-deploy` en [.github/workflows/deploy-vps-api.yml](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/.github/workflows/deploy-vps-api.yml).
  * `6115330` (`qa`): `chore(qa): update VPS SSH deploy handshake` (merge de `c0a9ba1` a `qa`).
* **Estado del repositorio:** `development` limpio (sin cambios pendientes en working tree tras los commits; solo artefactos locales `.qa/shots/` no rastreados si aplica).

---

## 📝 Bitácora Hardening Credenciales, Recuperación PIN Segura, Validación Estricta Correo/Números y Alertas en Vivo — 2026-12-16
* **Fallas corregidas:**
  1. `POST /api/Auth/request-pin` respondía `200 OK` sin comprobar existencia en BD y `ResetPasswordView` permitía avanzar del paso de PIN (`123456`) hacia nueva contraseña sin verificar en servidor ni requerir aprobación de Administradora/Asistente; `ResetRequestsPanel` solo leía `localStorage`.
  2. Alta individual y masiva de integrantes no exponía una contraseña inicial legible ni botón para enviarla desde `zorvela2026@gmail.com`.
  3. Validador de correo permitía dominios ficticios o errores de tipeo (`.con`, temporales) y los campos de cédula, WhatsApp, código postal y montos permitían escribir letras.
  4. Faltaba polling automático de notificaciones en `ConfigContext.tsx` y generación de alertas en backend para solicitudes de clave, postulaciones de *Trabaja con nosotros*, nuevos integrantes y pedidos web visibles para coordinación.
* **Implementación aplicada:**
  * **Backend `.NET 10`:** [ContactValidationHelper.cs](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/backend/YanbalPrestige.Api/Common/Security/ContactValidationHelper.cs) (RFC + antitemporales + DNS MX/A + validación estricta de dígitos/NIT/teléfonos/códigos postales), [PinCryptoHelper.cs](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/backend/YanbalPrestige.Api/Common/Security/PinCryptoHelper.cs), migración aditiva de `pines_restablecimiento` en [SchemaMigrator.cs](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/backend/YanbalPrestige.Api/Data/SchemaMigrator.cs), endpoints `/api/Auth/verify-pin`, `/api/Auth/reset-requests`, `/api/Auth/reset-requests/{id}/approve` en [AuthController.cs](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/backend/YanbalPrestige.Api/Controllers/AuthController.cs) y [AuthService.cs](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/backend/YanbalPrestige.Api/Services/Implementations/AuthService.cs) (bloqueo a los `5` intentos erróneos), y alertas en [LeadsController.cs](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/backend/YanbalPrestige.Api/Controllers/LeadsController.cs) y [ZoneOrderAssignmentHelper.cs](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/backend/YanbalPrestige.Api/Services/Implementations/ZoneOrderAssignmentHelper.cs).
  * **Frontend React:** [UserCredentialsModal.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/components/admin/users/UserCredentialsModal.tsx), [inputHelpers.ts](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/utils/inputHelpers.ts), acceso habilitado para Asistente en `/admin/usuarios` (`Solicitudes de Clave`), bloqueo de letras en formularios y polling de notificaciones cada `20 s` en [ConfigContext.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con ia/yanbal-prestige/frontend/src/context/ConfigContext.tsx).

---

## 📝 Bitácora Final de Seguridad Perimetral, Respaldos `.zip` Reales y Entrega — 2026-12-16 / 2026-12-17 *(Promovido a `main`: `3d4fa20` ➔ `6cc6627`)*
* **Guía técnica reutilizable completa:** [[Playbook_Hardening_Web_VPS_y_Respaldos_Reales]] *(resumen técnico aplicable a cualquier proyecto futuro con VPS Linux, .NET, MySQL, React y Vercel)*.
* **Capas endurecidas y desplegadas (`main` `3d4fa20` y `6cc6627`):**
  1. **WAF y Rate Limiting (`RequestWafMiddleware.cs`, `Program.cs`, `appsettings.json`):** bloqueo `403` ante sondas (`/.env`, `/.git`, `/wp-login`, `/../`) y escáneres (`sqlmap`, `nikto`, `nmap`, `masscan`, `gobuster`, etc.), `User-Agent` obligatorio en mutaciones API, rechazo `400 UNSAFE_PAYLOAD` contra SQLi/XSS en query y cuerpo JSON (`262_144` bytes máx., eximiendo campos de contraseña), y topes por IP (`AuthPermitLimit: 20`, `LeadsPermitLimit: 20`, `UploadPermitLimit: 40`, `TelemetryPermitLimit: 120`, `GlobalPermitLimit: 600`).
  2. **VPS Ubuntu `186.242.212.5` + Nginx + Vercel:** SSH únicamente con llave (`PasswordAuthentication no`, `PermitRootLogin prohibit-password`, `MaxAuthTries 4`), firewall `UFW` limitado a `22/80/443` (MySQL y `.NET` en `127.0.0.1`), `Fail2Ban` activo (`sshd` + `nginx-botsearch`), `server_tokens off`, HSTS `max-age=63072000; includeSubDomains`, CSP en [vercel.json](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/vercel.json), JSON-LD + `sitemap.xml` en Google Search Console y visibilidad **`PRIVATE`** en GitHub (`brayancortes22/yanbal-prestige`) manteniendo autodespliegue Vercel.
  3. **Cierre de brechas de negocio y sesión (`OrdersController.cs`, `AuthContext.tsx`, `ProtectedRoute.tsx`):** rechazo **`400 Bad Request`** en `POST /api/Orders` anónimo cuando intenta inyectar `payments`, recálculo estricto de `UnitPrice` y `Quantity` (`1..99`) desde MySQL bajo `InvoiceLock`, y verificación real de `GET /api/Auth/me` al arrancar (`isVerifyingSession`) para rechazar JWT falsos o roles adulterados en `localStorage` devolviendo `401` y redirigiendo a `/admin/login`.
  4. **Respaldos Completos `.zip` + UI Protegida (`BackupService.cs`, `MySqlSqlExporter.cs`, `DatabaseBackupWorker.cs`, `MaintenanceController.cs`, `BackupManagerCard.tsx`, `AdminMaintenanceView.tsx`):** exportación SQL real (`mysqldump` vía `MYSQL_PWD` + fallback ADO.NET) + carpeta `uploads/` + `architecture_manifest.json` (`excludesSecrets: true`) guardados en `App_Data/backups` cada `24 h` (retención `30 d`), descarga Blob autorizada y creación manual restringidas a `[Authorize(Roles = AuthRoles.Owners)]` (`401` anónimo / `403` `Asistente` / `404` anti-traversal) con auditoría `GENERAR_RESPALDO_MANUAL`. En producción se verificó `zorvela_respaldo_20261217_033517.zip` (`425` entradas: SQL real + `423` uploads).
* **Documentación de entrega en repositorio:** [MANUAL_DE_USO_ZORVELA.md](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/docs/MANUAL_DE_USO_ZORVELA.md) y [CONTRATO_ENTREGA_Y_MANTENIMIENTO_ZORVELA.md](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/docs/CONTRATO_ENTREGA_Y_MANTENIMIENTO_ZORVELA.md).

---

## 📝 Bitácora Ficha de Producto Flexible: Títulos Editables y Campos Libres — 2026-12-18 *(Promovido a `main`: `b73975e`)*
* **Qué fallaba:** Al crear un producto nuevo (incluso joyería o lociones), `ProductForm.tsx`, `apiMappers.ts`, `catalogCsv.ts`, `Product.cs` y `CatalogDtos.cs` prellenaban textos de crema facial (*"Fórmula Botánica"*, *"Paso 1: Limpia tu rostro..."*, *"Aplica antes de tu crema hidratante..."*), `ProductDermoTabs.tsx` siempre renderizaba los 5 bloques con 3 títulos fijos no editables y faltaban campos libres para productos como lociones.
* **Solución implementada (`c330f86` ➔ `6c1ec22` ➔ `b73975e`):**
  * **Títulos editables y arranque limpio (`ProductPdpFields.tsx`, `ProductForm.tsx`):** los 5 bloques PDP inician vacíos (solo placeholders) con título + contenido editables y botón opcional **`Cargar textos ejemplo`** según categoría; eliminados los fallbacks de skincare en `ProductDermoTabs.tsx`, `ProductPurchaseBox.tsx`, `ProductModal.tsx`, `apiMappers.ts`, `catalogCsv.ts`, `Product.cs` y `CatalogDtos.cs`.
  * **Constructor libre (`CustomSpecFieldsEditor.tsx` + `productSpecs.ts`):** botón **`+ Agregar título / dato`** (hasta `20` pares libres `Título + Valor`) persistidos en la columna JSON existente `ficha_categoria_json` (sin migración de MySQL) y ocultamiento total de bloques vacíos.
* **Verificación:** `dotnet build` (`0` errores/advertencias), `tsc -b`, `vite build` y `oxlint` (`0` errores, `12` avisos preexistentes); probado en `qa.zorvela.tech` con producto mínimo (`QA-MIN-01`) y loción personalizada (`QA-LOC-01`, luego eliminados), y promovido a producción (`main` `b73975e`, workflow `50439485508`).

---

## 📝 Bitácora Sincronización Nocturna — 2026-12-17 (Detalles de Cierre PIN Aprobado & Limpieza UI Respaldos)
* **Fixes específicos de las últimas 24h (`2026-12-16 19:37–22:34`) verificados en el historial Git:**
  * **Verificación directa con PIN aprobado (`80c56c5` ➔ `4b91e0f` ➔ `187fcae`):** Actualización de [ResetPasswordView.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/views/auth/ResetPasswordView.tsx) (`+98 / -11` líneas) para permitir al usuario avanzar directamente al paso de verificación cuando ya cuenta con un PIN aprobado por administración, evitando re-solicitar un nuevo código innecesariamente.
  * **Eliminación de tarjeta duplicada en mantenimiento (`dfafb2d` ➔ `44c8aad` ➔ `6cc6627`):** Corrección en [AdminMaintenanceView.tsx](file:///c:/Users/NITRO%20ACER/Desktop/proyectos%20con%20ia/yanbal-prestige/frontend/src/views/admin/AdminMaintenanceView.tsx) (`+1 / -11` líneas) para remover un `<BackupManagerCard />` duplicado tras la integración de respaldos `.zip`.
* **Estado actual (`2026-12-17`):** Sin nuevos commits hoy ni cambios pendientes en el working tree tras la promoción a `main` en `6cc6627`.
