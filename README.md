# Hunter Leads Explorer

App web para explorar y filtrar leads de [Hunter.io](https://hunter.io) directamente desde el browser. No requiere backend ni instalación.

## Demo

Abrí `index.html` en el browser, o deployá en GitHub Pages.

## Funcionalidades

- 🔑 Conexión con tu API key de Hunter.io (se guarda solo en memoria, no se persiste)
- 🔍 Filtros opcionales: email, nombre, apellido, empresa, cargo, dominio, país, industria
- 📋 Tabla de resultados con paginación
- 🪟 Modal de detalle por lead
- ✅ Badges de verificación de email
- 📱 Responsive

## Cómo usarla

1. Cloná o descargá este repo
2. Abrí `index.html` en tu browser
3. Ingresá tu [API key de Hunter.io](https://hunter.io/api-keys)
4. Hacé clic en **Conectar**
5. Filtrá y explorá tus leads

## Deploy en GitHub Pages

1. En tu repo → **Settings** → **Pages**
2. Source: `main` branch, carpeta `/ (root)`
3. La app queda disponible en `https://tu-usuario.github.io/nombre-repo`

## Seguridad

- La API key **no se guarda** en ningún lado (ni localStorage ni cookies)
- Todas las llamadas van directamente a `api.hunter.io` desde el browser
- No hay servidor intermedio

## Estructura

```
index.html   ← app completa (HTML + CSS + JS en un solo archivo)
README.md
```

## Endpoints utilizados

- `GET /v2/leads` — Lista y filtra leads con parámetros opcionales

## Próximos pasos sugeridos

- [ ] Exportar a CSV
- [ ] Crear / editar leads desde la interfaz
- [ ] Integración con Leads Lists
- [ ] Búsqueda por secuencias de email
