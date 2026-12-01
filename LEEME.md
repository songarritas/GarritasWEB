# Garritas Mías: web y panel

- `index.html`: la web.
- `panel.html`: el panel de Stefy (garritasmias.netlify.app/panel).
- `config.js`: conexión pública a Supabase. La clave es pública a propósito; la seguridad la ponen las reglas de la base.
- `_headers`: encabezados de seguridad.
- `netlify/edge-functions/`: límite de envíos por IP (4 por minuto y 10 cada 3 minutos).
- `.github/workflows/mantener-supabase.yml`: cron diario que mantiene activa la base.
- `.github/workflows/mantener-github.yml`: cron mensual que evita que GitHub apague el cron diario.

Cada cambio que se sube a este repositorio se publica solo en Netlify.

## Traído del sistema de AllCars (dic 2026)
- **Catálogo de diseños en la base** (`disenos` + bucket `disenos`): Stefy los carga, edita, ordena, oculta y marca como favoritos desde el panel. La web los lee y, si la base no contesta, muestra la lista escrita en `index.html` (no se rompe).
- **Métricas derivadas** en el panel: nada guardado, todo se calcula desde los registros. Los montos son el total estimado de la web, no lo cobrado.
- **Respaldo** descargable desde el panel: falla entero antes que salir incompleto. Si se crea una tabla nueva con datos del negocio, agregarla a `TABLAS_RESPALDO`.
- **Nada de lo público le pide un byte a un tercero**: las tipografías están en `/fuentes`. Antes de sumar un script o recurso de otro dominio, actualizar `/privacidad`.
- **SEO**: canonical, datos estructurados (Store + FAQPage con el mismo texto visible), `sitemap.xml` y `llms.txt`. Si cambia una pregunta frecuente, cambiarla también en el JSON-LD.
- **Privacidad** (`privacidad.html`) describe lo que la web hace de verdad: si se guarda un dato nuevo, se actualiza en el mismo cambio.
