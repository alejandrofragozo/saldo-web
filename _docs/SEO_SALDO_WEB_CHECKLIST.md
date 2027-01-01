# Checklist SEO — Saldo Web

> Actualizado: **2026-12-22** · Repo del sitio: `saldo-web` (`master`, GitHub Pages en
> https://alejandrofragozo.github.io/saldo-web/) · Estado: **Fases 1 y 2 publicadas
> y verificadas en producción (`edc36af`, `dcfd389`); GSC: propiedad verificada
> (prefijo de URL, desde 2026-07-26), 6 páginas nuevas indexadas 2026-12-22,
> `sitemap.xml` enviado (lectura inicial de Google pendiente) → en seguimiento
> (ver §Seguimiento); luego Fase 3 (enlaces, reseñas)**.
>
> Documento vivo: cada punto se revisa uno por uno y se anota su estado en el
> registro de abajo. Este checklist vive en `saldo-web/_docs/` (carpeta con
> prefijo `_`: GitHub Pages/Jekyll no la publica; no enlazarla desde el sitio).
> Antes estaba en `saldo-app/docs/`; se trasladó aquí el 2027-01-01 porque el SEO
> se gestiona desde este repo. Pendientes SEO relacionados: `_docs/PENDIENTES_SEO.md`.

**Objetivo:** que Saldo aparezca en Google para búsquedas de larga cola en
español («app para fiados», «app para controlar mis clientes», «app para llevar
control de las personas que me deben», «controlar créditos de mis clientes»,
«recordatorios de pago», etc.). Las genéricas son competitivas y requieren
contenido, autoridad y tiempo; Google Play/ASO sigue siendo canal principal.

**Leyenda de estados**

| Símbolo | Significado |
| --- | --- |
| ✅ | Hecho y verificado |
| ⚠️ | Pendiente de acción o verificación |
| ❌ | Falta (hay que crearlo/hacerlo) |
| ❓ | Decisión del propietario del producto |
| ⏳ | Propuesto, esperando aprobación |

---

## Registro (más reciente arriba)

| Fecha | Fase / Área | Estado | Detalle |
| --- | --- | --- | --- |
| 2026-12-22 | Seguimiento (programado) | ⚠️ Abierto | Revisar estado del sitemap el 2026-12-23 (ver §Seguimiento). Comprobado con UA de Googlebot y Google-InspectionTool: `sitemap.xml` responde 200 `application/xml`, sin redirecciones; en la tabla de GSC se muestra como `/sitemap.xml` (ruta relativa al prefijo de la propiedad, correcto = `https://alejandrofragozo.github.io/saldo-web/sitemap.xml`) |
| 2026-12-22 | GSC (indexación) | ✅ Hecho | Propietario: `sitemap.xml` enviado (por ahora «No se ha podido obtener», lectura inicial pendiente; el archivo responde 200 `application/xml`, 1244 B, 8 `<loc>`, sin BOM, y `robots.txt` lo anuncia). Inspeccionadas las 6 páginas nuevas: todas muestran «La URL está en Google» (indexadas el mismo día) |
| 2026-12-22 | Fase 2 (producción) | ✅ Verificado | Push del propietario: `saldo-web` `master` → `dcfd389`. Verificado en público sin caché: las 6 páginas nuevas 200 (24–29 KB) con canonical propio y JSON-LD; `sitemap.xml` 200 con 8 `<loc>`; `site.css` 22 405 B; footer del inicio con los 6 enlaces «Guías»; traducciones es/en/pt con las claves nuevas; assets 206 (`ai-receipt_es.webp`, MP4, póster, favicon). Propagación < 1 min |
| 2026-12-22 | GSC (estado) | ⚠️ En manos del propietario | Propiedad `https://alejandrofragozo.github.io/saldo-web/` (prefijo de URL) existente desde 2026-07-26, «Propietario verificado». Nota: `robots.txt` y estadísticas de rastreo solo existen en propiedades raíz; con prefijo de URL no aparecen. Inspección de URL ya muestra inicio y legal |
| 2026-12-22 | Fase 2 (local) | ✅ Hecha local; ⚠️ pendiente commit/push | 6 páginas creadas en `saldo-web` (`app-para-fiados/`, `control-de-deudas-clientes/`, `recordatorios-de-pago/`, `creditos-pequenos-negocios/`, `quien-me-debe/`, `asistente-ia-cobros/`); columna «Guías» en footer del inicio (+ claves es/en/pt); `sitemap.xml` con 8 URLs; `site.css` recompilado (22.4 KB). Validado: JSON-LD válido y FAQ visible idéntica, títulos/description/H1 únicos, enlaces y assets locales existen, sin typo `frogozo`, JSON de idiomas válidos, servidor local 200 en las 6 páginas + Edge headless OK (íconos, capturas, video con póster) |
| 2026-12-22 | Fase 2 (aprobación) | ✅ Aprobada | Propietario aprobó las 6 páginas y keywords «tal cual» |
| 2026-12-22 | Fase 1 (local) | ✅ Hecho local | Aplicados 1.1–1.9 en `saldo-web` (ver §Fase 1). CSS estático `assets/css/site.css` (20.5 KB) reemplaza Tailwind CDN; 12 PNG → WebP (capturas 585 KB → ~43 KB; IA ~170 KB → ~30 KB); `og-image.jpg` 1200×630 (61 KB); imágenes con `width`/`height`/`decoding`; FAQ visible + `FAQPage`, `MobileApplication`, `Organization` (con `sameAs` YouTube), `WebSite` JSON-LD. Verificado con servidor local + Edge headless (inicio es/en, legal, 404) y JSON válidos |
| 2026-12-22 | GSC (guía) | ⚠️ En manos del propietario | Paso a paso entregado (§Fase 3). `google9fa72cc5cf7360c1.html` verificado en producción (200, contenido correcto). Pendiente: añadir propiedad prefijo de URL, enviar sitemap, solicitar indexación |
| 2026-12-22 | Fase 2 (brief) | ⏳ Pendiente de aprobación | 6 páginas y keywords definidas en detalle (§Fase 2) para aprobación del propietario antes de crear contenido |
| 2026-12-22 | Fase 1 (producción) | ✅ Verificado | Push del propietario: `saldo-web` `master` → `edc36af`. Verificado en la URL pública con `curl` sin caché: `robots.txt` con sitemap correcto; `sitemap.xml` 200 (`application/xml`, 374 B); inicio con `description`, `canonical`, `og:image` 1200×630, `twitter:card`, JSON-LD, `site.css` y sin `cdn.tailwindcss.com`; FAQ visible; `site.css` 200 (20 518 B), `og-image.jpg` 200 (62 220 B), capturas WebP 200 (~44 KB / ~19 KB); PNG antiguos 404; legal con `description`/`canonical`/`site.css`; 404 personalizado con `noindex` y rutas `/saldo-web/`. Propagación de Pages: < 1 min tras el push |
| 2026-12-22 | Fase 1 (commit/push) | ✅ Hecho | Commit del propietario en `saldo-web`: `edc36af` «SEO Fase 1: meta completa, JSON-LD, sitemap, CSS estático y WebP» (`origin/master` sincronizado) |
| 2026-12-22 | Fase 3 (GSC) | ⚠️ Pendiente | Confirmar propiedad, enviar `sitemap.xml` y solicitar indexación (paso a paso a detallar cuando llegue el momento) |
| 2026-12-22 | Auditoría | ✅ Hecha | Solo lectura: confirmado robots.txt con dominio ajeno (`saldo.app` es de terceros en venta), sin sitemap, sin meta description/canonical/twitter/JSON-LD/hreflang, Tailwind por CDN, imágenes PNG sin dimensiones, footer con `#`. `saldo-app/saldo-site-dist` es copia antigua: no usar |

---

## Fase 1 — Técnica (solo `saldo-web`)

| # | Cambio | Archivos | Estado |
| --- | --- | --- | --- |
| 1.1 | `robots.txt`: `Sitemap: https://alejandrofragozo.github.io/saldo-web/sitemap.xml` (antes `https://www.saldo.app/sitemap.xml`, dominio ajeno de TopDomains) | `robots.txt` | ✅ |
| 1.2 | `sitemap.xml` con inicio y legal (`lastmod 2026-12-22`); `404.html` fuera por `noindex`/estado 404 | `sitemap.xml` | ✅ |
| 1.3 | Head de inicio: `meta description`, `canonical`, `hreflang es` + `x-default`, `theme-color`, OG completo (`site_name`, `locale es_CO`, imagen 1200×630 con dimensiones y alt, `url`, `type`), Twitter `summary_large_image`; `updateMetaTags()` ahora también actualiza `twitter:*` y `og:locale` al cambiar idioma | `index.html` | ✅ |
| 1.4 | Imagen de compartir 1200×630 (tarjeta con icono, título y captura) | `assets/img/og-image.jpg` | ✅ |
| 1.5 | JSON-LD: `Organization` (`sameAs` YouTube `@saldoappoficial`), `WebSite`, `MobileApplication` (FinanceApplication, `installUrl` Play, screenshots WebP, offer 0 COP), `FAQPage` (6 preguntas = FAQ visible). En legal: `description`, `canonical`, `theme-color` | `index.html`, `legal/index.html` | ✅ |
| 1.6 | Tailwind CDN fuera: CSS compilado y commiteado (`site.css` 20.5 KB; fuente `site.src.css`; comando de build en su cabecera). Aplicado en inicio, legal y 404 | `assets/css/site.css`, `assets/css/site.src.css`, 3 HTML | ✅ |
| 1.7 | Imágenes a WebP al tamaño de visualización: `app-screenshot_*.webp` 720×1560 (~42–44 KB), `ai-*.webp` 540×1170 (~17–31 KB); PNG originales eliminados; `width`/`height` + `decoding="async"` en todas; JS `updateScreenshot()` usa `.webp`. `og-image.jpg` 61 KB. Póster del video (108 KB) y MP4 (5.1 MB, `preload="metadata"` + `poster`) sin cambios | `assets/img/*`, `index.html` | ✅ |
| 1.8 | `404.html`: CSS y enlace a inicio absolutos (`/saldo-web/...`), `noindex`, sin FontAwesome (no se usaba) | `404.html` | ✅ |
| 1.9 | Footer: Facebook/Instagram `#` eliminados; queda YouTube real (`https://www.youtube.com/@saldoappoficial`); FAQ → `#faq` (sección nueva); Soporte → `mailto:alejo.fragozo@gmail.com`; `config.json` actualizado (fuera placeholders `#`) | `index.html`, `config.json` | ✅ |
| 1.10 | Extra: `saldo icono 512px.png` renombrado a `icon-512.png` (sin espacios en la URL; usado en JSON-LD y como fuente de `og-image.jpg`); sección FAQ visible con 6 preguntas reales traducidas es/en/pt | `assets/img/`, `index.html`, `assets/translations/*.json`, `index.html` | ✅ |

**Notas de build CSS:** al añadir páginas (Fase 2), agregarlas a `--content`
en el comando de `assets/css/site.src.css` y recompilar. El CSS resultante se
commitea; no se necesita herramienta para editar HTML que no use clases nuevas.

**Verificación en producción (2026-12-22, `edc36af`):**
- [x] `https://alejandrofragozo.github.io/saldo-web/robots.txt` muestra el sitemap correcto.
- [x] `.../sitemap.xml` responde 200.
- [x] Inicio carga sin `cdn.tailwindcss.com` y las imágenes `.webp` responden 200.
- [ ] Vista previa de WhatsApp/OG muestra `og-image.jpg` 1200×630 (verificar compartiendo el enlace desde un teléfono; el archivo ya responde 200 `image/jpeg`).

---

## Fase 2 — Contenido / SEO (aprobada; publicada y verificada en producción, `dcfd389`)

Criterio: búsquedas de larga cola en español (Colombia/LatAm), cada página
estática bajo `/saldo-web/<slug>/` responde a una intención concreta. Las
genéricas («app para controlar clientes») son competitivas; se atacan con la
combinación de estas páginas, autoridad y tiempo.

| Página (URL) | Keywords objetivo | Title | H1 | FAQ |
| --- | --- | --- | --- | --- |
| `app-para-fiados/` | «app para fiados», «app de fiados», «cuaderno de fiados», «libreta de fiados», «app para anotar fiados» | App para fiados: controla los fiados de tu tienda \| Saldo | App para fiados: lleva el cuaderno de fiados en tu celular | 6 |
| `control-de-deudas-clientes/` | «app para controlar clientes que me deben», «app para controlar deudas de clientes», «control de deudas de clientes» | App para controlar las deudas de tus clientes \| Saldo | Controla las deudas de tus clientes desde el celular | 5 |
| `recordatorios-de-pago/` | «app para recordatorios de pago», «recordatorio de cobro a clientes», «app para recordar cobros» | Recordatorios de pago para tus clientes \| Saldo | Recordatorios de pago para no olvidar ningún cobro | 5 |
| `creditos-pequenos-negocios/` | «control de créditos para pequeños negocios», «app para ventas a crédito», «crédito para tienda de barrio» | Control de créditos para pequeños negocios \| Saldo | Control de créditos para pequeños negocios y emprendedores | 5 |
| `quien-me-debe/` | «app para saber quién me debe», «app para llevar cuentas de clientes», «app para anotar quién me debe» | ¿Quién me debe? App para llevar cuentas de clientes \| Saldo | ¿Quién me debe? Lleva las cuentas claras de tus clientes | 5 |
| `asistente-ia-cobros/` | «asistente con IA para cobrar», «registrar pagos con foto», «app para leer comprobantes de pago» (diferenciador) | Asistente con IA para tus cobros y comprobantes \| Saldo | Tu asistente con IA para cobros: pregunta, registra y cobra | 5 |

Las páginas 1 y 5 se ajustaron levemente al redactar (title/H1 finales en la
tabla). `asistente-ia-cobros/` incluye el video de 20 s existente con póster y
las 3 capturas `ai-*.webp`; `quien-me-debe/` y `control-de-deudas-clientes/`
usan 2 capturas; las demás, 1. Nota real usada en IA: requiere internet, la IA
propone y el usuario confirma, gratis con preguntas de muestra / Premium con
cuota ampliada.

Contenido por página (600–900 palabras propias, sin duplicar texto entre
páginas): problema del usuario → cómo lo resuelve Saldo (solo funciones
reales, verificadas en el repo/app) → pasos concretos → FAQ visible de 4–6
preguntas únicas → CTA a Google Play. Capturas WebP con `width`/`height`
reutilizando las existentes.

Técnico por página: `title`, `H1`, `meta description` y `canonical` únicos;
`hreflang es` + `x-default`; OG/Twitter completos (usando `og-image.jpg`);
JSON-LD `BreadcrumbList` + `FAQPage` (+ referencia a la `MobileApplication`
del inicio); header/footer comunes reutilizando `site.css` (español, sin
selector de idioma); enlaces internos entre las 6 páginas y al inicio;
columna «Guías» en el footer del inicio; añadidas a `sitemap.xml`;
recompilar `site.css` con las páginas nuevas.

- [x] Aprobar páginas y keywords (propietario).
- [x] Crear las 6 páginas, enlazarlas, actualizar sitemap + recompilar CSS.
- [x] Verificar en local (servidor + Edge headless) y JSON-LD válidos.
- [x] Commit/push del propietario y verificación en producción (`dcfd389`).
- [x] GSC: reenviar `sitemap.xml` e inspeccionar y solicitar indexación de las 6
  páginas nuevas (enviado; todas «La URL está en Google» el 2026-12-22).
- [ ] GSC: confirmar que `sitemap.xml` pasa a «Correcto» con 8 URLs (si en
  2–3 días sigue «No se ha podido obtener», borrarlo y reenviarlo).
- [ ] Opcional: añadir un `<h1>` visible en `legal/index.html` (hoy el título
  del documento se pinta por JS; la página no tiene H1).
- [ ] `/en/` y `/pt/` estáticas: **abierto** (ver `PENDIENTES_SALDO.md` §6). Hoy
  solo hay URLs en español; las traducciones por JS (`?lang=`) no generan URLs
  indexables independientes y las vistas previas sociales quedan en español.
  Plan: mantener ES en la raíz y crear `/en/` y `/pt/` con slugs localizados,
  hreflang recíproco, sitemap actualizado y selector que navegue a cada URL.

---

## Fase 3 — Autoridad / medición

### Paso a paso Google Search Console (propietario)

Requisito: cuenta de Google (cualquiera sirve). El archivo de verificación
`google9fa72cc5cf7360c1.html` ya está publicado y responde 200 con
`google-site-verification: google9fa72cc5cf7360c1.html`.

1. Entrar a https://search.google.com/search-console y pulsar el selector de
   propiedad (arriba a la izquierda) → **Añadir propiedad**.
2. Elegir **Prefijo de URL** (NO «Dominio»: eso exige DNS y `saldo.app` no es
   nuestro) → escribir `https://alejandrofragozo.github.io/saldo-web/` (con la
   barra final) → **Continuar**.
3. En «Verificar la propiedad», abrir **Archivo HTML** (debe mostrar
   `google9fa72cc5cf7360c1.html`) y pulsar **Verificar**. Si dice que no se
   encuentra, abrir `https://alejandrofragozo.github.io/saldo-web/google9fa72cc5cf7360c1.html`
   en el navegador y esperar unos minutos. Resultado esperado: «Se ha
   verificado la propiedad».
4. Menú izquierdo **Sitemaps** → **Añadir un sitemap nuevo** → escribir
   `sitemap.xml` → **Enviar**. Debe listarse el sitemap con estado
   «Correcto» (tarda unos minutos) y 2 URLs descubiertas (inicio y legal;
   serán más con Fase 2).
5. Barra superior **Inspeccionar cualquier URL** → pegar
   `https://alejandrofragozo.github.io/saldo-web/` → Enter → **Solicitar
   indexación**. Repetir con `.../legal/index.html`. (Al añadir las páginas de
   Fase 2, solicitar también cada una.)
6. Revisar días después: **Indexación → Páginas** (qué está indexado y por
   qué no) y **Rendimiento** (consultas, impresiones, clics). Los datos de
   consultas aparecen solo cuando hay impresiones; la indexación inicial
   puede tardar de días a 1–2 semanas.

Notas: los «resultados enriquecidos» de `FAQPage` hoy Google casi solo los
muestra en webs gubernamentales/salud; el JSON-LD sigue siendo válido y útil.
GSC también puede descubrir el sitemap por `robots.txt`, pero enviarlo a mano
agiliza.

- [ ] Confirmar propiedad en GSC.
- [ ] Enviar `sitemap.xml` (estado «Correcto»).
- [ ] Solicitar indexación de inicio y legal.
- [ ] Enlaces desde ficha de Play, descripción de YouTube y redes.
- [ ] Conseguir reseñas en Play.
- [ ] Evaluar dominio propio más adelante (migración con canonical/redirecciones).

---

## Seguimiento (en curso)

| Cuándo | Qué revisar | Dónde | Si va mal |
| --- | --- | --- | --- |
| 2026-12-23 (mañana) | Estado de `sitemap.xml`: debe pasar de «No se ha podido obtener» a «Correcto» con 8 páginas descubiertas | GSC → Indexación → Sitemaps | Si sigue «No se ha podido obtener», borrar el sitemap de la lista (menú ⋮) y reenviar `sitemap.xml`; revisar de nuevo en 2–3 días |
| 2026-12-24 a 2026-12-26 | Confirmar sitemap «Correcto» (8 URLs); ver si aparecen las 8 páginas | GSC → Indexación → Páginas | Normal ver «Rastreada, actualmente sin indexar» al principio; esperar |
| ~2027-01-05 | Primeras consultas/impresiones por página; páginas indexadas | GSC → Rendimiento y → Indexación → Páginas | Revisar títulos/descripciones si hay impresiones sin clics |
| Después (Fase 3) | Enlaces a la web desde ficha de Play y descripción de YouTube; reseñas en Play; evaluar dominio propio | — | — |

Notas: GSC puede tardar de días a 1–2 semanas en mostrar datos de consultas
(las impresiones aparecen antes que los clics). La propiedad es de prefijo de
URL, por eso no muestra los informes de `robots.txt` ni estadísticas de
rastreo (solo existen en propiedades raíz); no es un error.

---

## Restricciones y acuerdos

- Los cambios del sitio van en `saldo-web`; el propietario hace commits y push.
- Cualquier cambio en producción requiere propuesta y aprobación previa.
- «Solo analizar» = estrictamente lectura.
- No tocar `E:\Backup_Critico_PreFormateo_2026-11-17`.
- Verificar en código antes de corregir; no asumir que algo existe.
