# Albardón · Stand (ventas, pintas por hora, gastos y caja): puesta en marcha

Archivos: `index.html` (la app), `firebase-config.js` (tus claves), `manifest.webmanifest` + `icon-*.png` (para instalarla como app) y `firestore.rules` (reglas de la base).

## 1. Crear la base en Firebase (≈10 min)
1. Entrá a https://console.firebase.google.com con tu cuenta de Google y tocá **Crear un proyecto** (nombre: `albardon-stand`). Podés desactivar Google Analytics.
2. En el menú **Compilación → Firestore Database** tocá **Crear base de datos**. Elegí una región cercana (por ejemplo `southamerica-east1`) y modo **producción**.
3. Dentro de Firestore, pestaña **Reglas**: borrá lo que haya, pegá el contenido de `firestore.rules` y tocá **Publicar**.

## 2. Obtener las claves
1. En la página principal del proyecto (ícono de engranaje → **Configuración del proyecto**) bajá hasta **Tus apps** y tocá el ícono **</>** (Web). Poné de nombre `stand` y registrá la app (sin Hosting).
2. Te muestra un bloque `firebaseConfig = { ... }`. Copiá cada valor.

## 3. Pegar las claves
Abrí `firebase-config.js` con un editor de texto (o en GitHub con el lápiz) y reemplazá cada `PEGAR_AQUI` por el valor correspondiente. Estas claves no son secretas: lo que protege los datos son las reglas y el código del local.

## 4. Subir a GitHub Pages
1. En https://github.com tocá **New repository**, nombre `stand-albardon`, **Public**, y creá el repositorio.
2. Tocá **uploading an existing file** y subí **todos** los archivos de esta carpeta (menos este LEEME, si querés). Confirmá con **Commit changes**.
3. Andá a **Settings → Pages**, en *Branch* elegí `main` y carpeta `/ (root)`, y guardá.
4. En un par de minutos queda en `https://TU-USUARIO.github.io/stand-albardon/`.

## 5. Usarla
1. Abrí el link en cada celular. La primera vez pide el **código del local**: inventen uno de al menos 8 letras o números (por ejemplo `albardon2026x`) y usen **el mismo en todos los celulares**. Quien no tenga el código no puede ver ni cargar datos.
2. Instalarla: en Android, menú del navegador → *Instalar app*; en iPhone, Compartir → *Agregar a pantalla de inicio*.
3. El indicador de arriba a la derecha dice "En línea" cuando está sincronizando.

## Notas
- Si cambian el código, los datos anteriores quedan guardados bajo el código viejo.
- El plan gratuito de Firebase (Spark) debería alcanzar de sobra para un local, pero revisen los límites vigentes en la consola.
- Cada celular guarda además una copia local, así que puede seguir contando sin señal y se sincroniza al volver la conexión.

## Qué incluye la app
- **Contador:** solo botones, como un cuentaganado. Con **+ Nuevo botón** se crea uno por cada estilo de cerveza y por cada producto (pinta, botella de cerveza, gaseosa, agua, agua saborizada u otro). Con **✎ Editar botones** se cambia el nombre, el tipo, el precio y el costo, o se borra un botón. Cada toque suma una venta con su hora; el "−" de la esquina resta una. Siempre cuenta en la jornada actual (de 06:00 a 06:00).
- **Ventas:** el resto de los datos del día: pintas, ventas, efectivo esperado en caja, detalle editable y tabla de ventas por hora. Acá se puede elegir otro día.
- **Caja:** el arqueo del día se alimenta solo con lo que se cuenta en el Contador.
- **Resumen:** totales del evento y gráfico de ventas por hora, día por día, en unidades o en dinero.
- **Gastos, Productos y Eventos:** igual que antes. En Productos se elige si es cerveza u otro producto.
- Todo se sincroniza entre celulares. Cada celular guarda sus propias ventas, así que dos personas tocando a la vez no se pisan.
