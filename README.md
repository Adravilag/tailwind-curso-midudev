# Buenas prácticas con Tailwind CSS v4.1 (Proyecto: tailwind-curso)

Este README resume patrones y consejos prácticos para trabajar con Tailwind CSS v4.1 en este proyecto. Está adaptado a la estructura y tooling actual: entrada `input.css`, salida `assets/output.css`, CLI oficial y animaciones de `@midudev/tailwind-animations`.

## 🧱 Estructura y build
- Entrada: `input.css`
- Salida generada: `assets/output.css`
- HTML principal: `index.html`
- CLI: `@tailwindcss/cli` 4.1.x
- Scripts:
  - `pnpm run build:styles` → compila en watch
  - `pnpm run build:styles:once` → compila una vez (ideal para CI o salida limpia)

Tips Windows/PowerShell:
- Si necesitas encadenar comandos, usa `;` (ej: `pnpm i ; pnpm run build:styles:once`).

## 🔎 Content scanning (@source)
Tailwind v4 usa content scanning embebido. Mantén actualizado `@source` en `input.css` con los archivos donde usas clases:
```css
@source "./index.html";
```
Si creas nuevos HTML/JS/TSX, añádelos, por ejemplo:
```css
@source "./index.html" "./src/**/*.ts" "./pages/**/*.html";
```

## 🎨 Theming y utilidades personalizadas
Este proyecto define variables y utilidades con las nuevas directivas de v4:
- `@theme`: colores, breakpoints y fuentes (por ejemplo `--font-sans`, `--font-montserrat`).
- `@utility`: utilidades reusables como `font-montserrat`, máscaras radiales y componentes de iconos.

Ejemplos:
```css
@theme {
  --color-primary: #09f;
  --breakpoint-md: 768px;
  --font-montserrat: "Montserrat", ui-sans-serif, system-ui, ...;
}

@utility font-montserrat {
  font-family: var(--font-montserrat);
}
```
Usa `font-montserrat` para títulos y `font-sans` (por defecto Inter) para cuerpo.

## 🅰️ Fuentes locales (Inter y Montserrat)
Se cargan con `@font-face` en `input.css`. Recuerda:
- `assets/output.css` vive en `assets/`, por eso las URLs de fuentes usan rutas relativas `./*.woff2`.
- Mantén `font-display: swap` para rendimiento.
- Evita pesos no usados para reducir tamaño; añade nuevos `@font-face` solo si los necesitas.

## 🧩 Plugins y animaciones
- `@plugin "@midudev/tailwind-animations"` ya está habilitado. Prefiere utilidades de animación declarativas (clases) sobre CSS ad‑hoc.
- Nombra animaciones de forma semántica y usa duraciones/funciones de timing consistentes.

## 🖼️ SVG sprites y `<use>`
- El sprite `assets/sprite.svg` se inyecta inline al cargar para que funcionen máscaras y fills.
- Usa `<use href="#icon-id">` y evita gradientes complejos si vas a reusar con `<use>`; los degradados pueden fallar según el contexto. Si necesitas color de `currentColor`, controla el color con utilidades de texto (`text-white`, `text-gray-300`, etc.).
- Cache busting: el loader agrega `?v=Date.now()` para evitar caché en dev.

## 🧪 Patrón de componentes con utilidades
Crea pequeñas utilidades para patrones repetidos:
- Botón de stack (círculo con icono): `btn-stack`
- Tamaños de icono: `btn-icon`
- Máscaras radiales: `mask-radial-*`

Ejemplo de uso:
```html
<a class="btn-stack bg-blue-100">
  <svg class="btn-icon"><use href="#react" /></svg>
</a>
```

## 📱 Responsividad
- Usa breakpoints del `@theme` (`sm`, `md`, `lg`) de forma progresiva.
- Prefiere `grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4` a media queries manuales.
- Para tarjetas densas, `grid-flow-dense` ayuda a un mejor packing visual.

## 🧼 Orden y legibilidad de clases
- Ordena las clases por grupo lógico: display → layout → spacing → color → efectos → estados.
- Mantén las clases relacionadas juntas (ej. `hover:` después de su propiedad base).
- Evita clases innecesarias si ya están cubiertas por utilidades personalizadas.

## ⚡ Rendimiento
- Mantén el `@source` acotado para que el JIT incluya solo las clases usadas.
- Reutiliza utilidades personalizadas para reducir duplicación de clases.
- Prefiere `transform-gpu` en animaciones para suavidad.
- Revisa el tamaño de `assets/output.css` en producción.

## 🧰 Desarrollo y DX
- Usa `build:styles` en paralelo al live preview del navegador.
- Si tu watcher se queda colgado, usa `build:styles:once` (salida limpia) para validar cambios.
- En localhost, el script hace cache-busting del CSS tras `DOMContentLoaded`.

## 🧯 Debug y fallos comunes
- “No aparecen estilos nuevos”: verifica `@source` incluye las rutas nuevas y reconstruye con `build:styles:once`.
- “Iconos SVG sin color”: revisa si hay reglas que fuerzan `fill: currentColor !important` y ajusta.
- “Gradientes en `<use>` no se ven”: simplifica a colores planos dentro del `symbol` o inyecta el SVG directamente.

## 🧪 Checklist antes de commit
- [ ] `pnpm run build:styles:once` termina OK.
- [ ] Sin clases huérfanas (scaneo correcto de `@source`).
- [ ] Utilidades personalizadas documentadas y reusadas.
- [ ] Fuentes y rutas verificadas en `assets/`.

## ▶️ Comandos útiles (PowerShell)
```powershell
# Instalar dependencias
pnpm i

# Compilar una vez
pnpm run build:styles:once

# Compilar en watch
pnpm run build:styles
```

## 📚 Enlaces
- Tailwind CSS v4.1: https://tailwindcss.com
- Tailwind CLI: https://tailwindcss.com/docs/installation
- Animaciones midudev: https://github.com/midudev/tailwind-animations
