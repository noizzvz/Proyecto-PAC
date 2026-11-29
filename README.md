# Proyecto-PAC
Plataforma web (PWA-ready) para el monitoreo y comparación geoespacial de precios de la canasta básica en Pedro Aguirre Cerda (DIDESE), con escaneo OCR de boletas, carga masiva CSV, sincronización B2B y panel analítico de inflación comunal.

# Observatorio Comunal de Precios (PAC)

Plataforma web responsiva (**PWA-ready**) desarrollada para la **Dirección de Desarrollo Económico y Social (DIDESE)** de la **Municipalidad de Pedro Aguirre Cerda** (Santiago, Chile). Su objetivo es transparentar los precios de productos de la canasta básica para los vecinos y entregar herramientas de fiscalización y monitoreo de inflación comunal por sector territorial.

---

## Funcionalidades principales

### Portal Ciudadano (Público)
- **Buscador geoespacial por radio caminable:** Búsqueda de productos por nombre, categoría o código de barras filtrando comercios cercanos (`500 m`, `1 km`, `1,5 km` y `3 km`) mediante consultas espaciales PostGIS.
- **Mapa comunal interactivo:** Visualización de sucursales adheridas en Pedro Aguirre Cerda con filtros por categoría y ofertas vigentes.
- **Ficha de producto e histórico:** Comparativa de precios entre locales y gráfico de evolución semanal de los últimos 6 meses.

### Gestión Municipal, Ingesta y Analítica (Privado / RBAC)
- **Escáner OCR de boletas (`/ingesta/ocr`):** Captura móvil en terreno con detección automática de RUT chileno (módulo 11) y emparejamiento textual/semántico contra el catálogo maestro.
- **Carga masiva por lotes (`/ingesta/masiva`):** Importación de archivos CSV/JSON con validación fila por fila y reporte de resultados.
- **Sincronización B2B (`/api/v1/precios/sync`):** API REST para integración directa con sistemas ERP/POS de comercios mediante autenticación *Bearer Token* (SHA-256).
- **Dashboard DIDESE (`/dashboard`):** Indicadores clave (KPIs) de variación de precios a 30 días y 6 meses, análisis por sector territorial (*La Victoria, Clotario Blest, José Joaquín Prieto, Departamental, Club Hípico*) y distribución por canal de captura.
- **Administración y control de acceso:** Gestión de comercios, georreferenciación de sucursales en mapa, emisión/revocación de tokens B2B y control de roles (`vecino`, `fiscalizador`, `comercio`, `admin`).

---

## Stack Tecnológico

- **Frontend & Backend:** Next.js 14 (App Router), React 18, TypeScript (`strict: true`), Tailwind CSS, Lucide Icons.
- **Base de Datos & Geoespacial:** Supabase (PostgreSQL + `PostGIS` + `pgvector`), vistas con `security_invoker`, funciones RPC y triggers de auditoría inmutable.
- **Mapas & Visualización:** Leaflet (`react-leaflet`) y Recharts.
- **Ingesta & Procesamiento:** Tesseract.js (OCR en español) y PapaParse (CSV).
- **Seguridad & Validación:** NextAuth.js (sesiones JWT cifradas), Middleware RBAC en Edge Runtime, Zod (`.strict()`), sanitización XSS, detección de SQL Injection, cabeceras HTTP OWASP y *rate limiting*.

---

## Estructura del Proyecto

```text
├── src/
│   ├── app/              # Vistas públicas/privadas y Route Handlers (/api/v1/*)
│   ├── components/       # Componentes UI, navegación y mapas dinámicos Leaflet
│   ├── lib/              # Lógica de negocio, validación Zod, seguridad OWASP, OCR y clientes Supabase
│   └── middleware.ts     # Guardia de autorización RBAC en Edge Runtime
├── supabase/
│   ├── migrations/       # Esquema relacional, índices GIST/IVFFlat, triggers y políticas RLS
│   └── seed.sql          # Datos semilla de productos, comercios, sucursales e histórico
└── tests/
    └── api.test.ts       # Suite automatizada de pruebas de integración y seguridad
