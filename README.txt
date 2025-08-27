# Ponche de Estudiantes — PWA (GitHub Pages)

## Publicar en GitHub Pages
1. **Repositorio** nuevo → sube *todos* los archivos de este zip en la raíz del repo (o en la carpeta `docs/` si usas Pages desde `/docs`).
2. **Settings → Pages**:
   - Source: `Deploy from a branch`.
   - Branch: `main` y Folder: `/ (root)` **o** `/docs` si usaste esa carpeta.
3. Espera a que termine el deploy (~1 min) y abre la URL de Pages.
4. Verás el botón **📲 Instalar app** cuando el navegador lo permita.

## Notas
- El **Service Worker** está en la raíz junto a `index.html`, con `start_url` y `scope` en `"."` para funcionar bajo subruta (ej. `usuario.github.io/tu-repo`).
- Los recursos se precargan con rutas **relativas** (sin `/` inicial) para evitar errores de scope.
- El PDF usa jsPDF desde CDN. Para tener PDF **offline**, abre la app una vez con conexión para que el SW guarde el script en caché *después* del primer uso.

¡Suerte! 🙌
