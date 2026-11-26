[LEEME.md](https://github.com/user-attachments/files/35476596/LEEME.md)
# Publicar el mapa interactivo en GitHub Pages

Este paquete contiene `index.html`, el mapa horizontal completo con sus estilos, datos e interacciones.

## Pasos
1. En GitHub, crea un repositorio nuevo. Puedes llamarlo `mapa-sumarios`.
2. Si quieres que la página sea pública, deja el repositorio como **Public**.
3. Dentro del repositorio, selecciona **Add file > Upload files**.
4. Sube `index.html` (no subas el ZIP completo).
5. Pulsa **Commit changes**.
6. Abre **Settings > Pages**.
7. En **Build and deployment**, elige **Deploy from a branch**.
8. En **Branch**, selecciona `main` y carpeta `/(root)`. Pulsa **Save**.
9. Espera a que GitHub Pages publique el sitio. La dirección tendrá este formato:
   `https://TU-USUARIO.github.io/mapa-sumarios/`
10. Abre esa dirección y comprueba que el mapa y sus filtros funcionen.

## Insertarlo en WordPress
Cuando tengas la URL pública, agrega un bloque **HTML personalizado** en WordPress y pega este código, reemplazando `URL-PUBLICA-DE-GITHUB-PAGES` por la dirección real:

```html
<iframe
  src="URL-PUBLICA-DE-GITHUB-PAGES"
  title="Mapa interactivo de sumarios administrativos"
  width="100%"
  height="900"
  style="border:0; width:100%; max-width:100%;"
  loading="lazy"
  allowfullscreen>
</iframe>
```

Si WordPress elimina también la etiqueta `iframe`, la administración del sitio deberá habilitarla o insertarla por otro mecanismo autorizado.
