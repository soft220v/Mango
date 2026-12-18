# Mango: cómo publicarla y usarla en tu celular

Mango es una app web instalable. La publicás gratis en GitHub Pages, la abrís en Chrome desde tu Android y la instalás como cualquier app. Tus datos quedan guardados solo en tu teléfono.

## 1. Publicarla en GitHub Pages (unos 5 minutos, sin programar)

1. Entrá a github.com con tu cuenta y tocá **New repository**.
2. Ponele de nombre `mango`, dejalo en **Public** y tocá **Create repository**.
3. En la página del repositorio vacío, tocá **uploading an existing file**.
4. Descomprimí el zip en tu computadora y arrastrá **el contenido** de la carpeta: `index.html`, `manifest.webmanifest`, `sw.js`, `LEEME.md` y la carpeta `icons`. Tocá **Commit changes**.
5. Andá a **Settings → Pages**. En *Branch* elegí `main` y la carpeta `/ (root)`, y tocá **Save**.
6. Esperá uno o dos minutos. Tu app queda en `https://TU-USUARIO.github.io/mango/`.

El repositorio público solo muestra el código. Tus datos y tu clave de IA nunca se suben: quedan en tu teléfono.

## 2. Instalarla en Android

1. Abrí el link en **Chrome**.
2. Tocá el menú de tres puntos y elegí **Instalar app** o **Agregar a la pantalla principal**.
3. Abrila desde el ícono del mango. La primera vez que toques el micrófono, Chrome te va a pedir permiso.

## 3. Primeros pasos

- Cargá tus cuentas (con el saldo actual), tus tarjetas (día de cierre y de vencimiento) y tus fijos: sueldo, alquiler, servicios e impuestos.
- Tocá el micrófono y hablá normal: *"gasté 45 lucas en el súper con la Visa en 3 cuotas"*.
- Otros comandos: *"quiero ahorrar para un viaje a Brasil, me sale 3 millones"*, *"vence mi Visa el 20"*, *"agregá leche y pan a la lista"*, *"recordame pagar el ABL el 22"*.
- Para mandar una promo o un gasto desde un mensaje, WhatsApp o mail: **Compartir → Mango**.

## 4. Inteligencia artificial (opcional)

Sin clave, Mango interpreta con sus propias reglas, gratis y sin conexión. Con una clave de la API de Claude, además entiende frases más libres, responde preguntas abiertas y lee fotos de tickets.

1. Creá una clave en platform.claude.com, en la sección de claves de API. Conviene ponerle un límite de gasto mensual a tu cuenta.
2. En Mango: **Configuración → Inteligencia artificial**. Pegá la clave y tocá **Probar conexión**.

Cada consulta a la IA tiene un costo chico en tu cuenta de Anthropic. El modelo por defecto es el más económico; podés cambiarlo en Configuración.

## 5. Datos y seguridad

- Todo se guarda en el navegador de tu teléfono. Si borrás los datos de Chrome o desinstalás la app, se pierden. Por eso conviene usar **Configuración → Descargar respaldo** cada tanto.
- El PIN evita miradas ajenas, pero no cifra los datos.
- Mango no pide ni guarda números completos de tarjeta, códigos de seguridad ni claves bancarias.
- Las cotizaciones del día vienen de DolarApi, y la historia del dólar y la inflación del INDEC, de ArgentinaDatos. Sin conexión, Mango usa los últimos valores guardados.

## 6. Límites de esta versión

- El dictado por voz funciona en Chrome para Android. En iPhone y en otros navegadores podés escribir en lugar de hablar.
- Todavía no lee las notificaciones del banco: eso requiere una app nativa de Android, que sería el paso siguiente.
- Los datos no se sincronizan entre dispositivos.

## Para actualizar la app

Subí los archivos nuevos al mismo repositorio, reemplazando los anteriores. Tus datos no se tocan. Si no ves los cambios, cerrá la app y volvé a abrirla.
