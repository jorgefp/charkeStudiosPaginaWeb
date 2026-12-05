# Charke Studios

Pagina web de Charke Studios, una empresa de desarrollo de software en Oruro, Bolivia.

## Publicar en Cloudflare

La pagina es estatica y sus archivos estan en `public/`. La configuracion `wrangler.toml` permite publicarla con `npx wrangler deploy`, sin un proceso de compilacion adicional.

Si conectas el repositorio a Cloudflare Pages, configura el comando de compilacion vacio y el directorio de salida `public`.

Para publicar desde Wrangler, usa `npx wrangler deploy` como comando de despliegue.
