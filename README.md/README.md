# Polinizando Oaxaca A.C. — Tablero Integral y Pruebas de Estrés

Tablero interactivo (React + Vite + TypeScript) desarrollado en Google AI Studio.

## Estado del repositorio

Este repositorio fue creado como parte del despliegue a Cloudflare Pages (plan Free, sin tarjeta bancaria).

**Nota importante:** la subida del código completo quedó incompleta. La sincronización directa de Google AI Studio con GitHub (GitHub sync) falló con el error "XSRF token is missing or invalid" después de autorizar la GitHub App "Google AI Studio" en la cuenta steff-sketch. El proyecto se descargó como zip desde AI Studio (4.2 MB), pero el entorno de navegador no permitió subir el zip ni los archivos extraídos a GitHub, por lo que solo se crearon manualmente package.json, vite.config.ts y tsconfig.json.

## Pendiente

- Subir el código fuente completo (index.html, src/, public/, wrangler.toml, etc.) desde una terminal local o cuando la sincronización de AI Studio con GitHub funcione.
- Conectar este repositorio a Cloudflare Pages (Workers & Pages > Create > Pages > Connect to Git) con build command "npm run build" y output directory "dist" en plan Free sin tarjeta.

## Despliegue

El despliegue público se realizó mediante Cloudflare Pages Direct Upload con el zip del proyecto. Ver el reporte final para la URL *.pages.dev.
