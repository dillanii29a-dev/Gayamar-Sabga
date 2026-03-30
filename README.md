# Gayamar Sabga — Diccionario Gunagaya · Español

Web app offline (PWA) con 3,498 entradas del diccionario escolar Gunagaya–Español.

## Cómo usar

### Opción 1 — Abrir directo (Chrome/Edge)
Arrastra `index.html` al navegador. La búsqueda funciona, pero el Service Worker
(que habilita la instalación como app) requiere un servidor.

### Opción 2 — Servidor local (recomendado)
```bash
# Con Python (viene instalado en Mac/Linux)
cd diccionario-guna
python3 -m http.server 8080

# Luego abre: http://localhost:8080
```

### Opción 3 — Publicar gratis en GitHub Pages
1. Sube esta carpeta a un repositorio en GitHub
2. Ve a Settings → Pages → Source: main branch
3. Tu app estará en `https://tuusuario.github.io/diccionario-guna`
4. Los usuarios pueden instalarla desde el navegador (botón "Instalar app")

## Archivos
- `index.html` — App completa (HTML + CSS + JS)
- `diccionario.json` — 3,498 entradas extraídas del PDF
- `sw.js` — Service Worker para funcionar offline
- `manifest.json` — Metadatos PWA (nombre, icono, colores)

## Funcionalidades
- Búsqueda Guna → Español
- Búsqueda Español → Guna
- Navegación por letras del alfabeto Gunagaya (a, b, d, e, g, i, l, m, n, o, r, s, u, w, y)
- Palabra del día (cambia cada día automáticamente)
- Funciona 100% offline después de la primera carga
- Instalable como app en Android y escritorio (Chrome/Edge)
- Resaltado de coincidencias en los resultados

## Fuente
Reuter Orán B. y Aiban Wagua — *Diccionario Escolar Gunagaya–Español* (2011)
Proyecto EBI Guna, financiado por la Embajada de España en Panamá.
