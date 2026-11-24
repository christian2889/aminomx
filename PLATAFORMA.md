# Aminos MX — Guía de la plataforma

Plataforma e-commerce completa: tienda pública conectada a base de datos,
panel de administración y cuenta del cliente con seguimiento de pedidos.

## Arquitectura

```
Vercel (sitio estático)                Supabase (proyecto: aminomx)
┌─────────────────────────┐            ┌──────────────────────────────────┐
│ index.html   Tienda     │──anon key─▶│ Postgres + RLS                   │
│ producto.html Ficha     │            │  products / orders / shipments   │
│ checkout.html Compra    │──sesión──▶ │  profiles / batches / coupons…   │
│ cuenta.html  Cliente    │            │ Auth (email + contraseña)        │
│ admin.html   Admin      │──staff───▶ │ Storage: product-images, coa     │
│ seguimiento.html Público│            │ Edge Functions:                  │
│ login.html   Acceso     │            │  send-email (Resend)             │
└─────────────────────────┘            │  skydropx-rates / -webhook       │
                                       └──────────────────────────────────┘
```

- **Proyecto Supabase:** `aminomx` (`hsjdiwqoakmcwultfksj`, us-east-1, plan Pro $10/mes)
- **URL API:** `https://hsjdiwqoakmcwultfksj.supabase.co`
- La clave de `js/config.js` es la **publishable** (pública por diseño);
  la seguridad real la aplica **Row Level Security** en cada tabla.

## Roles y accesos

| Rol       | Acceso                                                        |
|-----------|---------------------------------------------------------------|
| `customer`| Sus pedidos, direcciones y perfil (cuenta.html)               |
| `staff`   | Todo el panel admin excepto Ajustes                           |
| `admin`   | Panel completo + Ajustes + gestión de roles                   |

- El correo **casadomoglamping@gmail.com** se convierte en `admin`
  automáticamente al registrarse (tabla `admin_allowlist`).
- Existe un usuario semilla `admin@aminosmx.com` (cámbiale la contraseña
  en cuanto entres: Supabase → Authentication → Users, o desde tu perfil).
- Cambia roles desde **Admin → Clientes** (selector de rol por fila).

## Flujo de un pedido

1. Cliente agrega al carrito → `checkout.html` (requiere cuenta).
2. RPC **`create_order`** valida en el servidor precio, stock y cupón,
   descuenta stock, calcula envío (gratis ≥ $1,900 MXN) y crea el evento
   inicial. El cliente nunca fija precios.
3. **Pago con Stripe** (si eligió "Pago en línea"): se redirige a Stripe
   Checkout (tarjeta u OXXO, en MXN). El webhook firmado confirma el pago,
   marca `payment_status = paid` y avanza el pedido a `paid`.
   Si prefiere SPEI/WhatsApp, el pedido queda pendiente de pago y puede
   pagarlo después desde su cuenta con el botón **Pagar ahora**.
4. Admin lo ve en **Pedidos**: cambia estado (`pending → paid → processing →
   shipped → delivered`), registra pago y guía. Cada cambio crea un evento
   visible en la línea de tiempo del cliente.
5. Cliente sigue el pedido en **cuenta.html** o, sin cuenta, en
   **seguimiento.html** (número de pedido + correo, RPC `track_order`).

## Integración Stripe (pagos en línea)

> **¿Vercel o Supabase?** Todas las llaves secretas van en **Supabase →
> Project Settings → Edge Functions → Secrets**. En Vercel no se configura
> ninguna variable de entorno. Guía completa con la tabla de todos los
> secretos: **[INTEGRACIONES.md](INTEGRACIONES.md)**.


Funciones desplegadas: `stripe-checkout` (crea la sesión de pago) y
`stripe-webhook` (confirma el pago con firma verificada).
Acepta **tarjeta** (Visa/Mastercard/AMEX) y **OXXO** (hasta $10,000 MXN),
cobrando en **MXN**.

1. Crea tu cuenta en stripe.com y activa **México** como país de la cuenta.
2. Supabase → **Edge Functions → Secrets**:
   - `STRIPE_SECRET_KEY` = `sk_live_…` (o `sk_test_…` para pruebas)
   - `SITE_URL` = `https://www.aminosmx.com` (a dónde vuelve el cliente)
3. En Stripe → **Developers → Webhooks**, agrega el endpoint:
   `https://hsjdiwqoakmcwultfksj.supabase.co/functions/v1/stripe-webhook`
   con los eventos:
   - `checkout.session.completed`
   - `checkout.session.async_payment_succeeded`  ← OXXO pagado
   - `checkout.session.async_payment_failed`
   - `checkout.session.expired`
4. Copia el **signing secret** (`whsec_…`) al secret `STRIPE_WEBHOOK_SECRET`.

**Seguridad del cobro:** los importes se toman siempre de la base de datos
(nunca del navegador); la función valida que el pedido sea del usuario
(o de staff/admin al generar una liga de cobro), que no esté ya pagado ni
cancelado. El webhook exige firma HMAC-SHA256 válida con tolerancia de
5 minutos (anti-replay) y es idempotente: un pedido ya pagado no se
reprocesa, y nunca retrocede un pedido que ya avanzó.

**Prueba sin cobrar de verdad:** usa claves `sk_test_…` y la tarjeta
`4242 4242 4242 4242` (cualquier fecha futura y CVC).

## Integración Resend (correos)

Función desplegada: `send-email` (confirmación, enviado, entregado).
Para activarla:

1. Crea una cuenta en resend.com y verifica tu dominio.
2. Supabase → **Edge Functions → Secrets**:
   - `RESEND_API_KEY` = re_…
   - `FROM_EMAIL` = `Aminos MX <pedidos@tudominio.com>`
3. Listo: el checkout envía confirmación y el panel tiene botón
   "Enviar correo" por pedido. Sin la clave, la función responde
   `skipped` y lo registra en `email_log` (no rompe nada).

## Integración Skydropx (envíos)

Funciones desplegadas: `skydropx-rates` (cotiza/crea envío desde el panel)
y `skydropx-webhook` (recibe estados y avanza el pedido + correo automático).

Usa la **API v2 de Skydropx PRO** (OAuth2 `client_credentials`).

1. pro.skydropx.com → **Conexiones → API → Credenciales de aplicación**.
2. Secrets: `SKYDROPX_CLIENT_ID` (Clave de cliente / API Key),
   `SKYDROPX_CLIENT_SECRET` (Clave secreta del cliente),
   `SKYDROPX_WEBHOOK_SECRET` (inventa uno), y la dirección de origen
   `ORIGIN_STREET`, `ORIGIN_CITY`, `ORIGIN_STATE`, `ORIGIN_NEIGHBORHOOD`,
   `ORIGIN_ZIP`, `ORIGIN_PHONE`, `ORIGIN_EMAIL`.
3. En Skydropx → Configuración → **Conexiones webhook** registra
   `https://hsjdiwqoakmcwultfksj.supabase.co/functions/v1/skydropx-webhook`
   con método de autenticación **Token** y header `Authorization` (default).
   El token que captures ahí va igual en `SKYDROPX_WEBHOOK_SECRET`.
   La función corre con `verify_jwt = false` porque valida el token ella
   misma; con `verify_jwt = true` el gateway rechaza todo evento.
4. Mapa de estados: `picked_up`/`in_transit` → `shipped`,
   `delivered` → `delivered` (con correo automático al cliente en ambos).
   Nunca retrocede un pedido que ya avanzó.

**Guía automática:** al confirmarse un pago (webhook de Stripe), la guía se
genera sola en segundo plano con la MISMA tarifa que el cliente eligió y pagó
en el checkout; si esa tarifa ya venció (OXXO se paga días después), recotiza
y prefiere la misma paquetería/servicio o cae a la más barata. El pedido pasa
a `processing` y la línea de tiempo registra «Guía generada automáticamente ·
<número>». Si Skydropx rechaza, el pago NO se afecta: queda una nota interna
en el pedido y la guía se genera desde el panel.

Desde el panel (manual o reintento): **Pedido → Envío → Cotizar Skydropx**
lista las tarifas ordenadas por precio y **Generar guía** crea la guía con la
que elijas, llenando paquetería, número de guía, rastreo y PDF de la etiqueta.
Generar guías (manual o automático) descuenta saldo Skydropx, así que la
función lo permite solo a staff/admin.

Cada guía viaja con su carta porte: clave SAT de producto
`SKYDROPX_CONSIGNMENT_CODE` (default `53131619` · Cosméticos) y embalaje
`SKYDROPX_PACKAGE_TYPE` (default `4G` · caja de cartón).

**Entrega local en Ensenada (DiDi / asociados VIP).** DiDi no tiene API
pública de mensajería en México, así que el reparto se gestiona desde la app
DiDi (o con un asociado propio): la tienda solo ofrece la opción. En un CP
de Ensenada la entrega es **exclusivamente local**: `skydropx-rates` ni
siquiera cotiza paquetería y el checkout muestra solo "Entrega local ·
$100" (gratis desde el umbral nacional de $1,900, que aplica `create_order`
en el servidor). Al pagar, el pedido pasa a `processing`, la línea de tiempo
instruye al cliente a coordinar por WhatsApp y el panel muestra los pasos
(sin guía Skydropx; repartidor/rastreo se capturan a mano). Config en
`settings`, key `local_delivery`: `{ enabled, provider, service, cost_cents,
min_subtotal_cents, cp_prefixes }` — `cost_cents` es el precio y
`min_subtotal_cents` el "gratis desde" que se muestra al cliente.

> Ambas integraciones están **fail-safe**: sin secretos configurados el
> sistema opera manualmente (guías a mano en el panel, sin correos).

## Pago por transferencia SPEI (validación manual)

Stripe cubre tarjeta y OXXO; la **transferencia SPEI no pasa por Stripe**: es
un flujo propio con validación humana.

1. El cliente elige "Transferencia SPEI" y confirma. `create_order` aparta el
   stock y el pedido queda `pending` / `payment_status = pending`.
2. El checkout muestra en pantalla **monto, CLABE, cuenta, beneficiario y la
   referencia (número de pedido)** con botones de copiar, más accesos directos
   a WhatsApp y correo para mandar el comprobante. En paralelo sale el correo
   `spei_instructions` con los mismos datos.
3. Tú validas la transferencia en tu banca y, en **Admin → Pedido →
   "Confirmar pago recibido"**, el pedido pasa a `paid` y **se dispara la guía
   automáticamente** (o, si es entrega local en Ensenada, las instrucciones de
   reparto). El botón "Reenviar datos SPEI" repite el correo si el cliente lo
   pierde.

Los datos bancarios viven en `settings.bank_transfer`
(`{ enabled, bank, beneficiary, account, clabe, whatsapp, email,
hours_to_pay }`) — se editan sin tocar código ni redesplegar.

## Dirección inteligente en el checkout

- **CP → Estado/Ciudad/colonias** sin servicios externos: el catálogo SEPOMEX
  completo (~146k filas) vive en la tabla `postal_codes` (lectura pública).
  Al teclear un CP válido se llenan Estado y Ciudad y el campo Colonia
  sugiere las del CP. Recarga del catálogo: `tools/load-postal-codes.py`
  (cuenta staff).
- **Calle con Google Places (opcional):** pon una llave en
  `js/config.js → GOOGLE_MAPS_KEY` (Google Cloud → habilitar Places API →
  llave restringida al dominio aminosmx.com) y el campo "Calle y número"
  autocompleta direcciones de Google; al elegir una se llenan todos los
  campos y se recotiza el envío. Sin llave, el CP inteligente opera solo.
- La tienda **no emite factura**: el checkout ya no pide datos fiscales
  (términos §5 y aviso de privacidad actualizados).

## Inicio de sesión con Google

La página de acceso trae un botón "Continuar con Google" que **se muestra
solo** cuando el proveedor está activo en Supabase; mientras esté apagado, el
login se ve como siempre. Para encenderlo (una sola vez, ~10 min):

1. **Google Cloud Console** (sirve el mismo proyecto de la llave de Maps):
   - *APIs y servicios → Pantalla de consentimiento OAuth*: tipo **Externo**,
     nombre "Aminos MX", correo de soporte y dominio `aminosmx.com`;
     publica la app (no necesita verificación para el scope básico).
   - *APIs y servicios → Credenciales → Crear credenciales → ID de cliente
     de OAuth → Aplicación web*:
     - Orígenes JavaScript autorizados: `https://www.aminosmx.com`
     - URI de redirección autorizada:
       `https://hsjdiwqoakmcwultfksj.supabase.co/auth/v1/callback`
   - Copia el **ID de cliente** y el **secreto**.
2. **Supabase Dashboard → Authentication → Sign In / Providers → Google**:
   actívalo y pega ID y secreto. Guarda.
3. En **Authentication → URL Configuration** confirma que el *Site URL* sea
   `https://www.aminosmx.com` y que `https://www.aminosmx.com/*` esté en
   *Redirect URLs* (también lo usan el enlace mágico y el reset).

No hay que redesplegar nada: al guardar, el botón aparece en `/login`.

- Si el correo de Google ya tiene cuenta (p. ej. el Gmail admin), Supabase
  **enlaza la identidad** a la cuenta existente: mismos pedidos, mismo rol.
- El trigger `handle_new_user` ya toma el nombre del perfil de Google.
- Otros proveedores (Facebook, Apple…) se agregan igual: credenciales del
  proveedor → activarlo en Supabase → botón equivalente en `login.html`
  (los estilos `.btn-social` ya están).

## Descuentos por volumen (no acumulables con cupones)

Escalones tipo Amino Club, activos en todo el catálogo:
**2 uds −7.5% · 3+ −12.5% · 10+ −35%**.

- Cuentan **por compuesto**: las unidades de un producto suman entre sus
  concentraciones (5+15 mg del mismo péptido = 2 uds) y el escalón alcanzado
  descuenta toda esa línea.
- **No se acumulan con cupones**: `create_order` aplica el mayor de los dos,
  y el uso del cupón solo se registra cuando el cupón gana.
- El cobro real vive en `create_order`; la config en
  `settings.qty_discounts` `{ enabled, tiers:[{min_qty, percent}…] }` es
  editable sin redesplegar y alimenta la caja "Compra más, ahorra más" de la
  ficha, el descuento del carrito y el resumen del checkout.

## Promoción del sitio (cupón automático)

Un cupón "de banner" tipo Amino Club: hoy **RETA15 (−15% en todo)**.

- El cupón real vive en la tabla `coupons` y lo valida/cobra `create_order`
  en el servidor (como cualquier cupón).
- La llave `settings.promo` `{ enabled, code, percent, label_es, label_en }`
  enciende lo visual: banner en la barra superior, línea de descuento en el
  carrito y cupón **precargado** en el checkout con el descuento en vivo.
  El envío gratis se evalúa sobre el subtotal ya descontado, igual que en el
  servidor.
- Para **pausar la promo**: `settings.promo → enabled:false` (el cupón puede
  seguir activo para quien lo teclee, o desactívalo en Admin → Cupones).
  Para cambiarla: actualiza el cupón y la llave con el nuevo código/% —
  sin redesplegar.

## Catálogo: un producto por compuesto

- Las presentaciones (5/15/20 mg…) del mismo compuesto se **agrupan por
  nombre** en la tienda: una sola tarjeta con selector de concentración, y en
  la ficha un selector que navega entre variantes. Los relacionados no repiten
  compuesto.
- En la base **cada presentación sigue siendo su propia fila** en `products`
  (precio, stock y SKU independientes): el panel de admin, el carrito y los
  pedidos no cambian. Para que dos filas se agrupen basta que compartan
  `name` y categoría exactos; para separarlas, usa nombres distintos.

## Analítica (Vercel Web Analytics)

El sitio es estático, así que no usa el paquete `@vercel/analytics` ni el
componente de React: cada página pública carga
`<script defer src="/_vercel/insights/script.js"></script>` antes de
`</body>`. Vercel sirve ese endpoint solo cuando **Web Analytics está
habilitado** en el proyecto (Vercel → aminomx → Analytics → Enable); sin eso
el script responde 404 y no se cuenta nada.

`admin.html` queda fuera a propósito: es el panel interno y sus visitas
inflarían las métricas de la tienda. Al crear una página nueva, copia el
script antes de `</body>`.

## Base de datos (resumen)

- `products` + `product_images` (Storage `product-images`, subida desde el panel)
- `categories`, `batches` (+ COA PDF en Storage `coa`), `coupons`
- `orders` (+ `stripe_session_id`, `stripe_payment_intent`, `paid_at`)
  + `order_items` + `order_events` (línea de tiempo)
- `shipments` + `shipment_events` (guía, rastreo, Skydropx)
- `profiles` (roles), `addresses`, `email_log`, `settings`, `admin_allowlist`
- RPCs: `create_order`, `track_order`, `verify_batch` · Vista: `admin_stats`
- Migraciones en `supabase/migrations/` (ya aplicadas al proyecto).

## Pendientes recomendados

- [ ] Cambiar la contraseña del admin semilla.
- [ ] Registrarte con tu Gmail (quedarás como admin automáticamente).
- [ ] Configurar secretos de **Stripe**, Resend y Skydropx (arriba).
- [ ] Activar "Leaked password protection" (Supabase → Auth → Settings).
- [ ] Sustituir ilustraciones por fotos reales (Admin → Productos → Imágenes).
