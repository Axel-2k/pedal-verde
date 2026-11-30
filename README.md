# Pedal Verde — Axel Velásquez
Sitio académico con Astro 7 y Tailwind 4. El WhatsApp de contacto es 098 431 8519.

Sitio publicado: https://pedal-verde-axel.vercel.app

Repositorio: https://github.com/Axel-2k/pedal-verde

## Ejecutar
Instala Node.js 22.23.4 o superior (lo pide Astro 7). En esta carpeta:
```powershell
npm ci
npm run dev
```
Abre http://localhost:4321. Para generar el sitio: npm run build.

## Publicar en Vercel o Netlify
Importa la carpeta o su repositorio. Comando: npm run build. Directorio de salida: dist.
El ZIP de entrega excluye node_modules, dist y .env.

## Cambiar WhatsApp
Edita whatsapp (formato internacional sin +) y telefonoVisible en src/data/negocio.ts.
Guarda, comprueba ambos botones, ejecuta npm run build y vuelve a desplegar.
La URL publicada debe mostrar el cambio: verifica y recarga también desde el celular.

## Estructura
src/pages/index.astro compone la landing. Servicios.astro convierte las cuatro tarjetas del wireframe en una sección reutilizable. Explora.astro reúne las secciones de taller, pasos, alquiler y preguntas; Galeria.astro muestra la galería de fotos; los datos de contacto están en src/data/negocio.ts.
Tailwind 4 se configura con @tailwindcss/vite en astro.config.mjs y @import en global.css; no necesita tailwind.config.js.
El wireframe adjunto se creó antes del código; es un esquema digital SVG. Si el docente exige específicamente Figma/Penpot o papel, reprodúcelo allí y entrega la captura o fotografía real.
No hay precios, dirección exacta ni disponibilidad inventados.

## Mejoras visuales
Galeria.astro muestra seis fotos de Unsplash en mosaico. Se agregaron botones con icono de WhatsApp y brillo al pasar el cursor, cinta de servicios en movimiento, insignias flotantes en la portada, aparición suave de secciones al bajar (IntersectionObserver), botón flotante de WhatsApp y encabezado fijo. Todas las animaciones se desactivan si el sistema pide reducir movimiento.

Documentación: https://docs.astro.build/en/guides/styling/ y https://tailwindcss.com/docs/installation/framework-guides/astro

## Ampliación HTML y CSS
Explora.astro añade presentación del taller, pasos para coordinar una visita, modalidades de alquiler y preguntas frecuentes con details/summary. global.css contiene estilos propios, rejillas adaptables, estados de foco y reglas para movimiento reducido. El wireframe original conserva la primera planificación; estas secciones son una ampliación posterior.

## Mejoras de la revisión (noviembre 2026)
1. Botón principal unificado: todos los botones de contacto dicen «Conversemos por WhatsApp»; el número se muestra como texto.
2. Navegación: el logo vuelve al inicio (#inicio) y la flecha ↗ solo aparece en enlaces que abren WhatsApp o sitios externos.
3. Legibilidad: los avisos pequeños pasan de 12 px a 14 px con mejor contraste.
