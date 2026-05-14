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
| `dashboard_brecha_digital.png` | Panel visual con los 4 mapas temáticos a 150 dpi |

---

## Principales hallazgos

La región de Cusco presenta una marcada concentración de conectividad en el área metropolitana de la ciudad de Cusco y el Valle Sagrado, mientras que las provincias altoandinas como Espinar, Chumbivilcas y Canas muestran alta exclusión digital crítica (alta población estimada por VNL pero cobertura móvil casi nula). El Índice de Brecha Digital revela que aproximadamente el 60–70 % del territorio cusqueño pertenece a la categoría de "División Crítica", donde ni la urbanización ni la conectividad están presentes, evidenciando una desigualdad digital estructural que requiere intervención prioritaria en infraestructura de telecomunicaciones.
