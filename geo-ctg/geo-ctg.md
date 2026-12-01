# 🗺️ Geoportal Cartagena

Geoportal SIG desarrollado con **React + TypeScript + Vite** para visualizar, consultar y analizar información geográfica del Distrito de Cartagena de Indias.

Inspirado en plataformas como:

- ArcGIS Online
- ArcGIS Hub
- GeoNode
- IDECA Bogotá
- Infraestructuras de Datos Espaciales (IDE)

---

## 🎯 Objetivo

Construir una plataforma moderna para:

- Visualizar información geográfica.
- Consultar datos abiertos de Cartagena.
- Integrar servicios GIS públicos.
- Analizar información territorial.
- Generar dashboards geoespaciales.
- Servir como herramienta educativa y de transparencia territorial.

---

## 🚀 Stack Tecnológico

### Frontend

- React
- TypeScript
- Vite

### Cartografía Web

- Leaflet
- React Leaflet

### Gestión de Estado

- Zustand

### Consumo de APIs

- Axios
- TanStack Query

### Geoprocesamiento

- Turf.js

### Visualización de Datos

- Recharts

### UI

- TailwindCSS
- Lucide React

---

## 📂 Arquitectura

```text
src/
│
├── app/
│   ├── router/
│   ├── providers/
│   └── store/
│
├── pages/
│   ├── Dashboard/
│   ├── MapViewer/
│   ├── Metadata/
│   ├── Downloads/
│   └── Settings/
│
├── features/
│   ├── map/
│   ├── layers/
│   ├── search/
│   ├── geocoder/
│   ├── metadata/
│   ├── analytics/
│   └── downloads/
│
├── components/
│   ├── layout/
│   ├── map/
│   ├── sidebar/
│   ├── panels/
│   ├── charts/
│   └── ui/
│
├── services/
│   ├── arcgis/
│   ├── geojson/
│   ├── openData/
│   └── geoserver/
│
├── hooks/
├── context/
├── types/
├── utils/
├── assets/
└── styles/
```

---

# 📍 Características Principales

## Visor Cartográfico

- Navegación de mapa
- Zoom
- Coordenadas
- Escala gráfica
- Localización
- Cambio de mapa base

---

## Gestión de Capas

Capas previstas:

- Barrios
- Corregimientos
- Vías
- Equipamientos
- Instituciones educativas
- Zonas verdes
- Manglares
- Hidrografía
- Uso del suelo

---

## Búsqueda Geográfica

Permite buscar:

- Direcciones
- Coordenadas
- Barrios
- Corregimientos
- Instituciones
- Equipamientos

---

## Catálogo de Datos

Consulta de:

- Metadatos
- Fuentes oficiales
- Formatos disponibles
- Fecha de actualización
- Escalas cartográficas

---

## Dashboard Territorial

Indicadores:

- Área por barrio
- Población
- Uso del suelo
- Equipamientos
- Cobertura ambiental
- Densidad urbana

---

# 🧩 Estructura de Módulos

## Mapa

```text
features/map
│
├── components/
│   ├── MapContainer.tsx
│   ├── BaseMap.tsx
│   ├── ScaleControl.tsx
│   ├── ZoomControl.tsx
│   └── CoordinateViewer.tsx
│
├── hooks/
│   ├── useMap.ts
│   └── useCoordinates.ts
│
└── store/
    └── mapStore.ts
```

### Estado Global del Mapa

```ts
interface MapState {
  center: [number, number];
  zoom: number;

  setCenter: (coords: [number, number]) => void;
  setZoom: (zoom: number) => void;
}
```

---

## Capas

```text
features/layers
│
├── components/
│   ├── LayerPanel.tsx
│   ├── LayerItem.tsx
│   ├── LayerLegend.tsx
│   └── LayerTree.tsx
│
├── services/
│   ├── geojsonService.ts
│   ├── wmsService.ts
│   └── arcgisService.ts
│
└── store/
    └── layerStore.ts
```

### Modelo de Capa

```ts
export interface Layer {
  id: string;
  name: string;

  type:
    | "geojson"
    | "wms"
    | "arcgis";

  visible: boolean;
  opacity: number;
  url: string;
  legend?: string;
}
```

---

## Servicios GIS

```text
services/
│
├── arcgis/
│   ├── layerApi.ts
│   └── queryApi.ts
│
├── geojson/
│   └── geojsonApi.ts
│
├── openData/
│   └── cartagenaApi.ts
│
└── geoserver/
    └── wmsApi.ts
```

### Ejemplo ArcGIS REST

```ts
const BASE_URL =
 "https://services1.arcgis.com/...";

export async function getLayer(id:number){

 const response =
   await axios.get(
     `${BASE_URL}/${id}/query`,
     {
       params:{
         where:"1=1",
         outFields:"*",
         f:"geojson"
       }*     }
   );

 return response.dat*;
}
```

---

# 🗺️ Layout de*la Aplicación

```text
┌────────*Header ────────┐
│*Logo        Usuario    │
└────────*───────────────*

┌── Sidebar ─*───────────┐
│            │*          │
│ Capas      │        *  │*│ Búsqueda   │   MAPA*   │
│ Datos      │           │
* Descargas  │           │
│       *   *│           │
└────────────┴*──────────┘

┌──────*Panel Inferior ──┐
│*Estadísticas GIS       │
└────────*───────────────*
```

---

#*🛣️ Rutas

```text
*
│
├── /map*
├── /capas
├── /datasets
├── /ind*cadores
**─ /descargas
└── /config*racion
```

---

# 🎨 Sistema*de Diseño

## Paleta Cartagena*
```css
--color-primary: #0*3B6E;
--color-secondary:*#0FB5B2;
--color-ac*ent: #F7C843;
--color*danger: #C84B31;
--color*success: #3E7F4E;
*-color-sand: #F3E7*3;
--color-background: #FFF9*F;
--color-bougainvillea:*#B83A8D;
```

##*Tipografías

```text
Montserrat →*títulos y navegación
Inter → conte*idos y tablas
*``

---

# ⚙️ Instalación

*``bash
git clone https://github.com/usuario/geoportal-cartagena.git

*d geoportal-cartagena

npm install*```

---

# ▶️ Desarrollo

```bash*npm run dev
```

*plicación*disponible en:

```text
http://localhost:5173
```

---

# 🏗️ Build d* Producción

```bash*npm run build
```

---

#*📦 MVP v1

Objet*vos de la primera versión:

-*✅ React +*TypeScript + Vite
- ✅ Leaflet*- ✅ Panel de capas
- ✅ Visual*zación GeoJSON
- ✅ Búsqueda ge*gráfica
- ✅ Ficha de información
-*✅ Responsive
- ✅ Modo*oscuro
- ✅ Dashboard básico

---

**🚧 Roadmap v2

Func*onalidades futuras:

- W*S
- WFS
- Geoproces*miento con Turf.js
- Exportación G*oJSON*- Exportación Shapefile
- Compar*dor temporal
- Perfil altimétrico
* Geocodificación*- Imp*esión PDF
- Sistema de favoritos*- Compartir mapas
- Dashboard*avanzado

---

# 📜*Licencia

MIT License

*--

#*🇨🇴 Cartagena de Indias

Proyecto*orientado a la exploración*y visualización de datos territor*ales abiertos de Cartagena*de Indias, promoviendo el acceso*a la información geográfica y el d*sarrollo*de aplicaciones geoespaciales mode*nas*

