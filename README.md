# 🚌 GuaguaTime RD

**Simulador de rutas y costos del transporte público dominicano**

---

## 🚀 Cómo ejecutar

```bash
# Opción 1 — cualquier servidor estático
npx serve .

# Opción 2 — Python
python -m http.server 8000

# Opción 3 — VS Code Live Server
# Abre index.html y presiona "Go Live"
```

Abre `http://localhost:8000` en tu navegador.

> ⚠️ No abrir como `file://` (los módulos ES6 requieren servidor HTTP).

---

## 📋 Funcionalidades

- ✅ Selección de origen y destino entre 25 barrios/sectores dominicanos
- ✅ Rutas con guagua, concho, carro público, motoconcho y corredor BRT
- ✅ Tiempos y costos estimados con cálculo determinista documentado
- ✅ Comparación y ranking de rutas (por tiempo, costo o transbordos)
- ✅ Favoritos guardados en `localStorage`
- ✅ Alertas activas: lluvia 🌧️, hora pico 🚦, paro 🛑
- ✅ Modo oscuro (`prefers-color-scheme` + toggle manual)
- ✅ Mini-mapa esquemático SVG puro
- ✅ PWA: manifest + service worker para caching offline
- ✅ Modo ahorro de datos (reduce animaciones)
- ✅ HTML5 semántico, accesible (ARIA), sin frameworks

---

## 📐 Criterios de Cálculo

### Tiempo

```
tiempo_base = suma(tiempo_min de cada tramo)

Por cada alerta activa:
  tiempo = tiempo * (1 + tiempo_pct / 100)

tiempo_final = round(tiempo)  // al minuto
```

### Costo

```
costo_base  = suma(costo de cada tramo)
costo_extra = suma(costo_extra de alertas activas)
costo_final = costo_base + costo_extra
```

### Efectos de alertas

| Alerta | Tiempo extra | Costo extra |
|--------|-------------|-------------|
| 🌧️ Lluvia | +30% | RD$15 |
| 🚦 Hora pico | +50% | RD$10 |
| 🛑 Paro/Huelga | +80% | RD$25 |

Las alertas son **acumulativas** (se aplican todas las activas secuencialmente sobre el tiempo base).

### Ranking

- **Por defecto:** tiempo total ascendente
- **Alternativas:** costo total o número de transbordos
- `transbordos = tramos - 1`

---

## 🛠️ Tecnologías

- HTML5 semántico (`header/nav/main/section/article/footer`)
- CSS: Grid, Flexbox, variables CSS, convención BEM-inspired, sin frameworks
- JavaScript: módulos ES6, clases/funciones puras, `localStorage`, debounce, validación de formularios
- SVG puro para el mini-mapa
- PWA: `manifest.json` + Service Worker

---

## 📁 Estructura

```
guaguatime/
├── index.html       # App completa (HTML + CSS + JS inline modular)
├── manifest.json    # PWA manifest
├── sw.js            # Service worker
└── README.md        # Este archivo
```

---

🇩🇴 Hecho con amor por dominicanos, para dominicanos.
