# LIFE — App de gamificación personal ⚡

App web de gamificación de hábitos y metas. Un solo archivo, sin servidor, sin costo.

## Qué hace
- **Login** con nickname + contraseña (se guarda una vez, sin vencimiento).
- **Pantalla inspiradora** de bienvenida.
- **Perfil**: nombre, edad, peso, altura y foto.
- **Recompensas**: catálogo en 5 categorías ordenadas de mayor a menor costo; canje tipo carrito que descuenta monedas y bloquea si no hay saldo.
- **Mis Logros**: objetivos en 6 categorías con metas semanal/mensual/anual, registro de avance y % de cumplimiento. Otorga monedas al cumplir.
- **Rendimiento**: saldo de "puntos de vida", monedas ganadas/gastadas, gráfico meta vs ejecutado, donut de recompensas redimidas e historial.
- **Botón flotante (⊕)** en Recompensas y Mis Logros para añadir/editar en cualquier momento.

## Persistencia de datos
Los datos se guardan en `localStorage` del navegador, por usuario. Funciona sin
servidor y sin internet tras la primera carga. Cada nickname tiene su propio
espacio de datos en el dispositivo.

> Para sincronizar entre dispositivos puedes después conectar un backend gratuito
> (ej. Firebase). El código está organizado para que reemplaces las funciones
> `save()` y `loadState()` por llamadas a la nube.

## Cómo publicarlo GRATIS en una URL (GitHub Pages)

1. Crea una cuenta en https://github.com (gratis).
2. Crea un repositorio nuevo, por ejemplo `life-app`, marcado como **Public**.
3. Sube el archivo `index.html` (botón **Add file → Upload files**).
4. Ve a **Settings → Pages**.
5. En **Source** elige la rama `main` y carpeta `/ (root)`. Guarda.
6. En 1–2 minutos tu app estará en:
   `https://TU-USUARIO.github.io/life-app/`

Esa URL abre la app desde cualquier celular o computador.

### Alternativas igualmente gratuitas
- **Netlify Drop**: https://app.netlify.com/drop → arrastra el archivo, listo.
- **Vercel**, **Cloudflare Pages**, **GitLab Pages**: mismo principio.

## Uso local
Solo abre `index.html` en cualquier navegador. No requiere instalación.

## Tecnología
HTML + CSS + JavaScript puro (sin frameworks, sin build). Diseño responsivo
optimizado para smartphone.
