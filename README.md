# Pedal Verde — Axel Velásquez
Sitio académico con Astro 7 y Tailwind 4. El teléfono es el ejemplo de la consigna.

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
src/pages/index.astro compone la landing. Servicios.astro convierte las cuatro tarjetas del wireframe en una sección reutilizable. Explora.astro reúne las secciones de taller, pasos, alquiler y preguntas; los datos de contacto están en src/data/negocio.ts.
Tailwind 4 se configura con @tailwindcss/vite en astro.config.mjs y @import en global.css; no necesita tailwind.config.js.
El wireframe adjunto se creó antes del código; es un esquema digital SVG. Si el docente exige específicamente Figma/Penpot o papel, reprodúcelo allí y entrega la captura o fotografía real.
No hay precios, dirección exacta ni disponibilidad inventados.

Documentación: https://docs.astro.build/en/guides/styling/ y https://tailwindcss.com/docs/installation/framework-guides/astro

## Ampliación HTML y CSS
Explora.astro añade presentación del taller, pasos para coordinar una visita, modalidades de alquiler y preguntas frecuentes con details/summary. global.css contiene estilos propios, rejillas adaptables, estados de foco y reglas para movimiento reducido. El wireframe original conserva la primera planificación; estas secciones son una ampliación posterior.
