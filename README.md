# Brecha Digital Territorial — Análisis Ráster Cusco

## Descripción del proyecto y pregunta de investigación

Este proyecto mide la **brecha digital territorial** en la región de Cusco, Perú, comparando dos capas ráster derivadas de satélite:

- **VNL 2025** (NASA Black Marble): radiación nocturna como indicador indirecto de urbanización y densidad poblacional.
- **Kernel de cobertura móvil 2019** (OSIPTEL, 50 m): densidad de cobertura de red móvil como indicador de acceso a internet.

**Pregunta de investigación:** ¿Qué patrones espaciales de desigualdad digital existen entre las zonas urbanas conectadas y las zonas rurales excluidas digitalmente en la región de Cusco?

---

## Dependencias e instalación

```bash
pip install -r requirements.txt
```

Bibliotecas requeridas:

| Biblioteca | Versión mínima |
|-----------|---------------|
| rasterio  | 1.3.0 |
| numpy     | 1.24.0 |
| matplotlib | 3.7.0 |
| scipy     | 1.10.0 |
| seaborn   | 0.12.0 |
| pandas    | 2.0.0 |

---

## Cómo ejecutar el notebook

1. Clona el repositorio y coloca los archivos ráster en la carpeta `data/`:
   - `VNL_cusco__2025.tif`
   - `kernel_cobmovil2019_50m (1).tif`

2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```

3. Abre y ejecuta el notebook de principio a fin:
   ```bash
   jupyter notebook notebooks/digital_divide_cusco.ipynb
   ```

> **Nota:** Los archivos ráster no se suben al repositorio (listados en `.gitignore`). Descárgalos desde la carpeta de Drive proporcionada por el curso.

---

## Estructura del repositorio

```
raster-digital-divide/
│
├── data/                              # Datos de entrada (no versionados)
│   ├── VNL_cusco__2025.tif
│   └── kernel_cobmovil2019_50m (1).tif
│
├── notebooks/
│   └── digital_divide_cusco.ipynb    # Notebook principal de análisis
│
├── output/                            # Resultados generados por el notebook
│   ├── vnl_norm.tif                   # Luces nocturnas normalizadas
│   ├── conn_norm.tif                  # Conectividad normalizada
│   ├── ibd_brecha_digital.tif         # Índice de Brecha Digital
│   ├── clasificacion_brecha.tif       # Clasificación territorial (4 clases)
│   └── dashboard_brecha_digital.png   # Figura compuesta final
│
├── README.md
└── requirements.txt
```

---

## Descripción de archivos de salida

| Archivo | Descripción |
|---------|-------------|
| `vnl_norm.tif` | Capa VNL normalizada al rango [0,1] usando percentiles [2–98] |
| `conn_norm.tif` | Capa de conectividad normalizada al rango [0,1], reproyectada y alineada con VNL |
| `ibd_brecha_digital.tif` | Índice de Brecha Digital = VNL_norm − Connectivity_norm, rango [−1, 1] |
| `clasificacion_brecha.tif` | Clasificación 2×2: urbano/rural × conectado/excluido |
| `dashboard_brecha_digital.png` | Panel visual con los 6 capas temáticas a 300 dpi |

---

## Principales hallazgos

El **91.79 % del territorio de Cusco** (953 524 píxeles, ≈205 143 km²) cae en la clase "División Crítica" (VNL < 0.15 y conectividad < 0.15), lo que revela una exclusión digital casi total en zonas rurales y altoandinas. La correlación de Pearson entre las luces nocturnas y la cobertura móvil es débil pero estadísticamente significativa (r = 0.094, p = 3.56 × 10⁻⁸), confirmando que la expansión de la conectividad no sigue el patrón espacial de la urbanización. La prueba t de Welch entre la Clase 1 (Conexión Urbana) y la Clase 4 (División Crítica) arroja t = 413.64 (p ≈ 0, d de Cohen = 5.85), un efecto de magnitud enorme que evidencia la brecha estructural entre las áreas metropolitanas conectadas y el vasto territorio rural sin cobertura.
