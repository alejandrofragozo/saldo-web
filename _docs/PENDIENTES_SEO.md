# Pendientes SEO — Saldo Web

Documento de trabajo (2027-01-01). Aquí se trasladó el frente SEO que estaba en `saldo-app/PENDIENTES_SALDO.md` §6, porque el sitio y su SEO se gestionan desde este repo (`saldo-web`). Checklist detallado de fases y seguimiento GSC: [`SEO_SALDO_WEB_CHECKLIST.md`](SEO_SALDO_WEB_CHECKLIST.md).

> Nota: `_docs/` empieza por `_`, por lo que GitHub Pages (Jekyll) no publica su contenido. No enlazar estos archivos desde páginas del sitio.

## Indexación en inglés y portugués

**Estado verificado (2027-01-01, rama `master`, último commit `517496a`):**
- Solo existen páginas estáticas **en español**: inicio `/`, 6 guías (`app-para-fiados/`, `control-de-deudas-clientes/`, `recordatorios-de-pago/`, `creditos-pequenos-negocios/`, `quien-me-debe/`, `asistente-ia-cobros/`) y `legal/index.html`. El sitemap (`sitemap-saldo.xml`, 8 URLs) y las URLs inspeccionadas en GSC (`quien-me-debe`, `creditos-pequenos-negocios`, `recordatorios-de-pago`, `control-de-deudas-clientes`, `app-para-fiados`) son todas en español.
- El inicio y `legal/index.html` traducen por JavaScript con `?lang=en|pt` sobre la **misma URL**; los textos ya están en `assets/translations/{es,en,pt}.json` y las capturas en `assets/img/*_{es,en,pt}.webp`; `legal/en/` y `legal/pt/` solo tienen los `.md`.
- `hreflang` actual: solo `es` y `x-default` (apuntando a la URL en español). No hay alternates `en` ni `pt`, ni URLs distintas por idioma.
- Consecuencia: **las búsquedas en inglés y portugués no tienen ninguna página que Google pueda posicionar**; `?lang=` no genera una URL indexable propia ni coincide con `hreflang`. La web solo capta búsquedas en español (la ficha de Play sí está localizada, pero la web no).

**Propuesta (SEO internacional estático, sin romper lo ya indexado):**
1. **Mantener las URLs en español en la raíz** tal cual (no cambiar rutas ya indexadas) y crear árboles estáticos `/en/` y `/pt/` con slugs localizados, por ejemplo:
   - EN: `/en/`, `/en/who-owes-me/`, `/en/customer-debt-control/`, `/en/payment-reminders/`, `/en/small-business-credit/`, `/en/credit-app-for-shops/`, `/en/ai-collection-assistant/`, `/en/legal/`.
   - PT: `/pt/`, `/pt/quem-me-deve/`, `/pt/controle-de-dividas-clientes/`, `/pt/lembretes-de-pagamento/`, `/pt/creditos-pequenos-negocios/`, `/pt/app-para-fiados/`, `/pt/assistente-ia-cobrancas/`, `/pt/legal/`.
   - Los slugs exactos se validan con una búsqueda de palabras clave en EN/PT: p. ej. «app to track customer debts», «who owes me app», «store credit app», «app para fiado», «quem me deve app».
2. Cada página nueva: `html lang` correcto (`en` / `pt-BR`), `title`, `description`, H1, FAQ visible y JSON-LD (`FAQPage`, `WebPage`, `BreadcrumbList`) traducidos y adaptados; canonical propio; `og:locale` correcto.
3. Cluster `hreflang` recíproco en las **tres** versiones de cada página (ES, EN, PT y `x-default` → español) y actualizar el `hreflang` de las páginas en español actuales para incluir EN/PT.
4. Selector de idioma que navegue a la URL del idioma (en vez de `?lang=`); sin redirección forzada por `navigator.language`, como mucho una sugerencia discreta.
5. Sitemap: todas las URLs (ES+EN+PT) con alternates `xhtml:link`, o sitemaps por idioma + índice; resubmit en GSC (propiedad prefijo ya verificada) e inspeccionar las nuevas URLs.
6. Actualizar el estado en `_docs/SEO_SALDO_WEB_CHECKLIST.md` (hoy la línea de `/en/` y `/pt/` figura como pendiente).

**Trabajo principal:** traducir/revisar el contenido de las 6 guías (son textos long-tail; conviene adaptación, no traducción literal) y el inicio/legal; reutilizar los assets ya localizados. Cualquier push a `saldo-web` lo aprueba y ejecuta el owner.

**Decisiones pendientes:**
- Prioridad y alcance: ¿solo inicio + 6 guías, o también legal en `/en/` y `/pt/`?
- ¿Se hace antes o después de la revisión de la ficha de Play (saldo-app `PENDIENTES_SALDO.md` §3) para alinear mensajes y palabras clave?
- Confirmar slugs EN/PT antes de crear páginas.
