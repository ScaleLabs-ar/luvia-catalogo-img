# Luvia — imágenes de catálogo para Meta

Fotos de producto de la tienda con el marco de Luvia aplicado.
Se generan con `brandear.py` (repo interno) a partir de la API de Tiendanube.

- 1080×1080, JPG
- El nombre de cada archivo es `sha1(url_original)[:16]`
- `index.json` lista los hashes disponibles

Las consume el feed de catálogo de Meta vía GitHub Pages.
