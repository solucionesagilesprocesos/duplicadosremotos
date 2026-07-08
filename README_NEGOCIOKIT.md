# NegocioKit - Seguimiento Operativo + Análisis IA

## Qué incluye
- Pestaña **Seguimiento**: duplicados AGR/REMOTOS, filtros con check, ranking de socios y Store ID, exportación Excel y correo Outlook.
- Pestaña **Análisis IA**: consulta a Gemini usando datos de Google Sheets publicados.
- API key protegida en Netlify Functions. La clave **no aparece en el HTML**.
- Sin carga manual de PDFs ni Excel.

## Fuentes conectadas
- REPORTE PEDIDOS IVAN: `gid=1984583369`
- BASE STORE ID: `gid=1903331283`
- ESTADO DE PEDIDOS: `gid=578376611`

## Deploy en Netlify
1. Sube este ZIP a Netlify.
2. Netlify detectará:
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Functions: `netlify/functions`
3. En Netlify entra a: **Site configuration > Environment variables**.
4. Agrega:
   - `GEMINI_API_KEY` = tu API key de Gemini
   - opcional: `GEMINI_MODEL` = `gemini-2.5-flash`
5. Redeploy.

## Nota sobre Outlook
El botón Outlook descarga el Excel y abre el correo con destinatarios, asunto y cuerpo. Por seguridad del navegador, el adjunto automático directo no siempre es permitido.
