# NutriTrack Argentina

Aplicación web instalable (PWA), gratuita y de código abierto. Los registros y cálculos se guardan localmente en el dispositivo mediante IndexedDB. No requiere cuenta ni servidor.

## Instalar en Android
1. Publicá el contenido de esta carpeta en un repositorio público de GitHub.
2. En el repositorio: **Settings → Pages → Deploy from a branch → main → /(root) → Save**.
3. Esperá a que GitHub Pages publique el sitio.
4. Abrí la URL `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/` desde Chrome en Android.
5. Menú ⋮ → **Instalar aplicación** o **Agregar a pantalla principal**.

También se puede usar desde el navegador. Para funcionamiento offline, abrí la app una vez con Internet y esperá que cargue.

## Qué incluye
- Diario por fecha y comidas.
- Calorías y macros calculados localmente a partir de valores por 100 g.
- Revisión de interpretación antes de guardar.
- Búsqueda en una base inicial de alimentos y marcas comercializadas en Argentina.
- Alimentos personalizados.
- Historial, exportación e importación de copias JSON.
- PWA con caché offline.

## Límites importantes
Esta versión inicial **no incluye un modelo de lenguaje equivalente a ChatGPT**, escáner de códigos de barras ni consulta online de catálogos. El asistente tiene un intérprete local acotado: no inventa un resultado cuando no reconoce el alimento. Los datos de la base son valores orientativos genéricos/de referencia, no fichas verificadas de cada presentación comercial. Revisá siempre la etiqueta del producto y reemplazá los valores con los de tu envase.

No se usa una API paga ni se envían tus datos a un servidor. Por eso no hay cargos, cuotas de API ni dependencia de una cuenta externa.

## Privacidad y respaldo
Los datos permanecen en el almacenamiento del navegador/dispositivo. Borrarlos del navegador puede eliminarlos. Exportá copias periódicas desde **Herramientas → Exportar copia** y guardalas en un lugar seguro.

## Desarrollo
Archivos estáticos: HTML, CSS y JavaScript. No necesita compilación ni dependencias.
