# Stripe Wallet

Aplicación en **PHP puro** (sin framework ni Composer) que integra **Stripe** como pasarela de pago para recargar la billetera de los usuarios de una plataforma.

- Los usuarios depositan con **Stripe Checkout** (página de pago hospedada por Stripe).
- Un **webhook** recibe los cambios de estado de cada pago y, cuando un pago se confirma, abona el monto a la billetera.
- Una pantalla de **consulta** busca el estado de cualquier transacción en la API de Stripe a partir de su ID.

Frontend con Bootstrap 5 y base de datos PostgreSQL.

---

## Requisitos

| Requisito | Versión | Notas |
|---|---|---|
| PHP | 8.1 o superior | Extensiones `curl` y `pdo_pgsql` activas (ver paso 2) |
| PostgreSQL | 13 o superior | |
| Cuenta de Stripe | — | Solo se usa el modo de prueba; no pide datos bancarios |
| Stripe CLI | última | Para recibir webhooks en `localhost` (ver paso 6) |

Los comandos están para PowerShell en Windows; en Linux o macOS son equivalentes.

## Instalación

### 1. Descargar el proyecto

```powershell
git clone https://github.com/juanesvanegas/wallet.git
cd wallet
```

### 2. Activar las extensiones de PHP

Abre el `php.ini` que usa tu PHP (`php --ini` muestra la ruta; en XAMPP es `C:\xampp\php\php.ini`) y quita el `;` del inicio de estas líneas:

```ini
extension=curl
extension=pdo_pgsql
```

Comprueba que quedaron activas:

```powershell
php -m | Select-String "curl|pdo_pgsql"
```

### 3. Configuración

```powershell
Copy-Item .env.example .env
```

Edita `.env`:

| Variable | Descripción |
|---|---|
| `APP_URL` | URL donde corre la app. Stripe vuelve a ella después del pago. |
| `APP_CURRENCY` | Moneda de las billeteras (`usd`). |
| `APP_TIMEZONE` | Zona horaria para mostrar las fechas (`America/Bogota`). |
| `APP_DEBUG` | `true` muestra el detalle de los errores (útil en desarrollo). Viene en `false` para no exponer datos como la conexión a la BD. |
| `DB_*` | Conexión a PostgreSQL. |
| `STRIPE_SECRET_KEY` | Llave secreta de prueba (`sk_test_...`). Ver abajo cómo obtenerla. |
| `STRIPE_WEBHOOK_SECRET` | Secreto de firma de los webhooks (`whsec_...`). Ver el paso 6. |
| `CURL_CA_BUNDLE` | Ruta a un archivo de certificados para cURL. Déjalo vacío salvo que las llamadas a Stripe fallen con `unable to get local issuer certificate` (pasa en XAMPP para Windows); en ese caso usa `C:/xampp/apache/bin/curl-ca-bundle.crt`. |

**Llave de Stripe:** en el [Dashboard de Stripe](https://dashboard.stripe.com) activa el **modo de prueba** (interruptor *Test mode* / *Sandbox*), entra a [Developers → API keys](https://dashboard.stripe.com/test/apikeys), pulsa **Reveal test key** en *Secret key* y copia el valor completo (`sk_test_...`). La *Publishable key* (`pk_test_...`) no se usa. Nunca uses una llave `sk_live_`: cobra dinero real.

> `.env` contiene secretos: no se sube al repositorio y está fuera de `public/`, así que el servidor web nunca lo expone.

### 4. Base de datos

```powershell
createdb -U postgres stripe_wallet
psql -U postgres -d stripe_wallet -f database/schema.sql
```

Si Windows no encuentra `createdb` o `psql`, están en la carpeta `bin` de PostgreSQL, por ejemplo `C:\Program Files\PostgreSQL\18\bin\`. Usa la contraseña del usuario `postgres` que pusiste al instalarlo; es la misma que va en `DB_PASSWORD`.

El script crea las tablas y dos usuarios de prueba con su billetera en cero. Se puede ejecutar de nuevo sin perder datos.

### 5. Servidor

```powershell
php -S localhost:8000 -t public
```

Abre <http://localhost:8000>.

La carpeta pública es `public/`. Con Apache o Nginx, el *document root* debe apuntar ahí y no a la raíz del proyecto, y `APP_URL` debe ser la URL con la que se abre la app.

### 6. Webhooks en local (Stripe CLI)

Stripe solo puede enviar webhooks a una URL pública. En desarrollo, Stripe CLI recibe los eventos y los reenvía a `localhost`.

Instalación en Windows:

```powershell
winget install Stripe.StripeCli
```

Cierra y vuelve a abrir la terminal para que reconozca el comando `stripe`. Otras formas de instalarlo (scoop, macOS, Linux): <https://docs.stripe.com/stripe-cli>.

En otra terminal, con el servidor del paso 5 corriendo:

```powershell
stripe login
stripe listen --forward-to localhost:8000/webhook.php
```

`stripe login` abre el navegador para autorizar tu cuenta de Stripe. Si prefieres no hacerlo, usa tu llave directamente: `stripe listen --api-key sk_test_... --forward-to localhost:8000/webhook.php`.

`stripe listen` muestra `Your webhook signing secret is whsec_...`. Copia ese valor en `STRIPE_WEBHOOK_SECRET`. No hace falta reiniciar el servidor, porque `.env` se lee en cada petición. Deja la terminal abierta mientras pruebas: si se cierra, los webhooks no llegan.

---

## Cómo probar

1. Ve a **Depositar**, elige un usuario y un monto (por ejemplo `25.00`) y pulsa **Ir a pagar**.
2. En la página de Stripe usa una tarjeta de prueba, cualquier fecha futura y cualquier CVC:

   | Tarjeta | Resultado |
   |---|---|
   | `4242 4242 4242 4242` | Pago exitoso |
   | `4000 0000 0000 0002` | Pago rechazado |
   | `4000 0025 0000 3155` | Pide autenticación 3D Secure |

   Stripe puede ofrecer pagar en la moneda local (por ejemplo COP). Es su conversión automática: el cliente ve y paga en pesos, pero Stripe informa el pago en la moneda original (`usd`) y la billetera se abona en dólares.

3. Stripe te devuelve a `success.php`. En la terminal de `stripe listen` aparecen los eventos (`checkout.session.completed`, `payment_intent.succeeded`, …) con respuesta `200`.
4. En **Billeteras** el saldo aumentó y la transacción aparece como *Exitosa*.
5. En **Consultar estado**, pega el ID (`pi_...` o `cs_test_...`, que también se puede abrir desde la tabla) o el número de la transacción.

**Si el webhook no llega:** detén `stripe listen`, haz un pago y abre la transacción en **Consultar estado**. Verás que Stripe dice *succeeded* y el registro local sigue *Pendiente*. El botón **Sincronizar con Stripe** aplica el estado y abona la billetera una sola vez.

---

## Estructura

```
stripe-wallet/
├─ public/               ← document root: solo lógica, sin HTML
│  ├─ index.php          saldos y últimas transacciones
│  ├─ deposit.php        valida el depósito → crea la sesión de Checkout
│  ├─ success.php        retorno desde Stripe (solo informa)
│  ├─ status.php         consulta de estado en la API + sincronización
│  └─ webhook.php        notificaciones de Stripe (responde JSON)
├─ view/                 ← páginas HTML completas con Bootstrap (fuera de public/)
│  ├─ index.php
│  ├─ deposit.php
│  ├─ success.php
│  └─ status.php
├─ src/
│  ├─ bootstrap.php      autoload, sesión, conexión PDO, render() y helpers
│  ├─ constants.php      valores fijos: valores por defecto, montos mín./máx., Checkout, colores de estado
│  ├─ labels.php         todos los textos: mensajes, errores y nombres de estado (label('clave'))
│  ├─ Config.php         lee .env y expone la configuración (Config::currency(), …)
│  ├─ Models/            datos de la BD como objetos
│  │  ├─ User.php            usuario + saldo de su billetera
│  │  └─ Transaction.php     depósito, constantes de estado, isCredited(), stripeId()
│  ├─ Repositories/      todas las consultas SQL; devuelven modelos
│  │  ├─ Repository.php      base: conexión PDO y transaction()
│  │  ├─ UserRepository.php
│  │  ├─ TransactionRepository.php
│  │  └─ WebhookEventRepository.php
│  └─ Services/          lógica de negocio
│     ├─ StripeClient.php    llamadas a la API con cURL y verificación de firma
│     ├─ StripeApiException.php
│     ├─ WalletService.php   crear el depósito, mapear estados, abono idempotente
│     └─ WebhookService.php  verificar, deduplicar y procesar los webhooks
├─ database/schema.sql
└─ .env.example
```

Capas:

- **Páginas (`public/`)**: leen la petición, validan el formulario, llaman a un servicio o repositorio y muestran una vista. `webhook.php` solo maneja la parte HTTP y delega en `WebhookService::handle()`.
- **Servicios**: reglas de negocio. No escriben SQL.
- **Repositorios**: el único lugar con SQL. Devuelven objetos `User` y `Transaction`, no arreglos.
- **Modelos**: objetos de solo lectura con los datos y pequeños métodos de consulta.
- **Configuración**: nada lee `.env` directamente; todo pasa por `Config`. Los valores fijos están en `constants.php` y los textos en `labels.php` (se leen con `label('deposit.invalid_amount')`).
- **Tipado**: `declare(strict_types=1)` en todas las clases, modelos con propiedades tipadas (`int`, `?string`, `DateTimeImmutable`). La entrada HTTP se valida con `input_int()` / `input_string()` (`filter_var`) en lugar de convertir con casts.

Las clases se cargan solas (autoload en `bootstrap.php`); cada clase vive en un archivo con su mismo nombre.


---

## Flujo

```
Usuario            App (PHP)                         Stripe
  │  Depositar $25   │                                  │
  ├─────────────────►│ INSERT transaction (pending)     │
  │                  ├─ POST /v1/checkout/sessions ────►│
  │◄── 303 redirect ─┤                                  │
  ├──────────── paga con tarjeta ──────────────────────►│
  │◄──────────── redirect a success.php ────────────────┤
  │                  │◄── POST webhook.php (firmado) ───┤ checkout.session.completed
  │                  │  verifica firma                  │ payment_intent.succeeded
  │                  │  status = succeeded              │
  │                  │  balance += 2500 (una sola vez)  │
  │                  ├── 200 ──────────────────────────►│
  │  Consultar pi_…  │                                  │
  ├─────────────────►├─ GET /v1/payment_intents/pi_… ──►│
  │◄── estado ───────┤                                  │
```

### Estados

| Interno | Viene de Stripe cuando… |
|---|---|
| `pending` | La sesión está abierta o el PaymentIntent espera un método de pago. |
| `processing` | El pago se envió pero el método es asíncrono y aún no confirma. |
| `succeeded` | Sesión `complete` + `paid`, o PaymentIntent `succeeded`. **Solo aquí se abona.** |
| `failed` | El último intento de cobro fue rechazado (PaymentIntent con error, o evento `checkout.session.async_payment_failed`). El usuario puede reintentar en la misma sesión. |
| `canceled` | PaymentIntent cancelado. |
| `expired` | La sesión de Checkout expiró sin pago (24 h por defecto). |


