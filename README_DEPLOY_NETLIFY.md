# NegocioKit Seguimiento + IA Gemini - Deploy limpio en Netlify

Este ZIP está listo para subir a GitHub como proyecto limpio.

## Archivos importantes
- `src/App.tsx`: frontend React.
- `netlify/functions/data.js`: backend que lee Google Sheets.
- `netlify/functions/analyze.js`: backend que llama a Gemini.
- `netlify/functions/shared.js`: lógica de lectura, cruce y resumen.
- `netlify.toml`: configuración de build y functions.

## Configuración Netlify
Build command:

```bash
npm run build
```

Publish directory:

```text
dist
```

Functions directory:

```text
netlify/functions
```

## Variables de entorno
Agregar en Netlify:

```text
GEMINI_API_KEY = tu_api_key
```

Opcional:

```text
GEMINI_MODEL = gemini-2.5-flash
```

## Prueba rápida
Después del deploy abre:

```text
/.netlify/functions/data
```

Debe devolver JSON. Si devuelve HTML, Netlify no desplegó las Functions.

```text
/.netlify/functions/analyze
```

En GET debe devolver JSON con método no permitido. Si devuelve HTML, sigue siendo problema de deploy, no de Gemini.
