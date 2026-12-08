# Portafolio de Aplicaciones por Oficio — Jhonny Torres

Sitio web estático construido con React, Vite y Tailwind CSS para mostrar tus aplicaciones organizadas por profesión u oficio, recibir solicitudes de acceso y recibir ideas para nuevos proyectos.

## Aplicaciones incluidas

- **Lacería y Manualidades**
  - **Círculo A4**: Plantillas circulares exactas listas para imprimir en hoja A4.
  - **Lazo Costo**: Calculadora de costos reales y precio sugerido por unidad y docena.
- **Almacén y Logística**
  - **Ruta Stock**: Control de inventario, ubicaciones y rutas de reposición para almaceneros.
- **Apps Varias**
  - **Sonora Local**: App de música ligera y práctica para escuchar canciones en el día a día.

---

### Opción 1: Subir únicamente la web ya compilada (solo carpeta `dist`)

Si quieres subir al repositorio **solo los archivos finales de la página web** (sin código fuente ni configuraciones):

1. Abre una terminal en la carpeta del proyecto (requiere tener Node.js instalado) y ejecuta:
   ```bash
   npm install
   npm run build
   ```
2. Se creará la carpeta `dist/` con el `index.html`, los estilos y las imágenes optimizadas.
3. Crea un repositorio en GitHub y sube **únicamente el contenido que está dentro de `dist/`** (por ejemplo, arrastrando el `index.html` y la carpeta `assets/` desde la web de GitHub con **Add file → Upload files**).
4. En GitHub entra a **Settings → Pages**, selecciona **Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`, y guarda.

---

## Cómo editar tus apps o agregar nuevas en el futuro

Todo el contenido principal está centralizado en un solo archivo:

- **`src/data/portfolioData.ts`**:
  - `CREATOR_PROFILE`: nombre, correo y usuario de WhatsApp.
  - `PROFESSIONS`: categorías por oficio y el color único de cada una.
  - `PORTFOLIO_APPS`: lista de aplicaciones (puedes agregar nuevas apps o colocar el enlace real en `demoUrl`).
