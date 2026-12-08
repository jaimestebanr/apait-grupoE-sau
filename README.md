# APAIT · Proyecto GEE · Grupo E · Pantano de Sau (sequía de 2024)

Algoritmos de procesado y análisis de imagen. Aplicación a teledetección · Grado en Ingeniería Informática (UPM) · Curso 2026–2027

**Autores:** Alejandro Cruz Palomo, Eva Pombo Carrascosa, Jaime Esteban Reaño

## Pregunta del proyecto

¿Cuánto se redujo la lámina de agua del pantano de Sau hasta su mínimo en la sequía de 2024 y cuánto tardó en recuperarse?

## Resultados principales

| Magnitud | Valor |
|---|---|
| Máximo de superficie (2019–2025) | 464 ha (2020-07-11) |
| Mínimo de superficie | 112 ha (2024-02-11) |
| Pérdida entre máximo y mínimo | 352 ha (75,9 %) |
| Recuperación (80 % del máximo, ≈ 371 ha) | 2025-05-13, 457 días después del mínimo |
| Umbral | MNDWI > 0 (Otsu en el mínimo: 0,095; la validación da lo mismo con ambos) |

**Validación con puntos fotointerpretados (n = 80: 50 no agua, 30 agua).** Primera revisión: exactitud global 0,90 y Kappa 0,775, con 8 omisiones. El análisis de errores mostró que eran 8 puntos de referencia mal colocados en la cola NO del embalse (sin agua en la imagen del mínimo; MNDWI ≈ −0,4 y dentro de la zona JRC). Tras recolocarlos sobre agua: exactitud 1,00 y Kappa 1,00. Son pocos puntos y no se probaron los píxeles mezclados del borde. Random Forest (comprobación de sensibilidad): 109,8 ha en el mínimo frente a 110,2 ha con el umbral.

**Superficie frente a volumen embalsado (ACA, n = 220 fechas).** Pearson r = 0,966 (R² = 0,933). Ajuste lineal: volumen (hm³) = −53,8 + 0,448 · superficie (ha). El ajuste cuadrático apenas mejora al lineal: la relación es casi lineal, con más dispersión entre 300 y 400 ha. El volumen mínimo de la ACA (1,99 hm³) es del 2024-03-07; la serie de superficie solo usa fechas Sentinel-2 válidas.

## Datos y método

| Elemento | Valor |
|---|---|
| Sensor | Sentinel-2 L2A (`COPERNICUS/S2_SR_HARMONIZED`) |
| Máscara de nubes | Cloud Score+ (`GOOGLE/CLOUD_SCORE_PLUS/V1/S2_HARMONIZED`), `cs_cdf` ≥ 0,60 |
| Periodo | 2019-01-01 a 2025-12-31 |
| Índice | MNDWI = (B3 − B11) / (B3 + B11), agua si MNDWI > 0 |
| Zona de análisis | Extensión máxima histórica de JRC Global Surface Water (`max_extent`) dentro del AOI |
| AOI | Rectángulo `[2.30, 41.95, 2.419, 42.02]` (lon/lat, WGS84) |
| Escala | 30 m para la serie, 20 m para mapas y validación |
| Fechas válidas | Mosaicos diarios con más del 95 % de la zona sin nubes |
| Filtro de atípicos | Se descartan fechas con superficie < 85 % de la mediana de las fechas a ±20 días (falsos mínimos por nubes finas o niebla) |
| Recuperación | Primera fecha tras el mínimo con ≥ 80 % de la superficie máxima |
| Exportación | ETRS89 / UTM 31N (EPSG:25831) para los rasters. El shapefile lo exporta Earth Engine en EPSG:4326 (las tablas no admiten otro CRS) |

## Scripts y orden de ejecución

Todos se ejecutan en el Code Editor de GEE (JavaScript). Los parámetros están al principio de cada script.

| Orden | Script | Qué hace |
|---|---|---|
| 1 | `scripts/01_serie_agua_sau.js` | Serie de superficie 2019–2025, máximo, mínimo, % perdido, recuperación y mapa de frecuencia. Exporta `serie_agua_sau` |
| 2 | `scripts/02_umbral_otsu_sau.js` | Compara MNDWI > 0 con Otsu en mínimo, fecha intermedia y máximo, con histogramas |
| 3 | `scripts/03_validacion_sau.js` | Matrices de confusión con los puntos de `datos/puntos_validacion_sau.csv`, relación superficie–volumen con la ACA y Random Forest de comprobación |
| 4 | `scripts/04_mapa_final_sau.js` | Mapa final (máximo, mínimo y agua perdida), leyenda, panel de cifras y exportaciones |

### Cómo reproducir

1. Ejecutar el script 1 y, en la pestaña Tasks, ejecutar `serie_agua_sau`. Subir el CSV como asset (Assets → New → Table upload) y compartirlo en lectura.
2. Poner la ruta del asset en `SERIE_ASSET` de los scripts 1, 3 y 4.
3. Subir `datos/aca_sau.csv` como asset y poner su ruta en `ACA_ASSET` del script 3.
4. Ejecutar el script 2 con `FECHA_MIN` y `FECHA_MAX` (`2024-02-11` y `2020-07-11`).
5. En el script 3, los puntos de validación son las capas `puntosAgua` (30) y `puntosNoAgua` (50), fotointerpretadas sobre la imagen de `FECHA_VAL`. Se pueden importar desde `datos/puntos_validacion_sau.csv` (columna `clase`: 1 = agua, 0 = no agua; geometría en `.geo`).
6. Ejecutar el script 4 y las tres exportaciones desde Tasks.

## Assets y datos propios

- `datos/aca_sau.csv`: volumen embalsado de Sau en las fechas de la serie (columnas `fecha`, `vol_hm3`, `pct`). Fuente: Agència Catalana de l'Aigua, datos abiertos de la Generalitat de Catalunya (conjunto «Quantitat d'aigua als embassaments de les Conques Internes de Catalunya»).
- `datos/serie_agua_sau.csv`: salida del script 1 (columnas `fecha`, `ha_agua`, `fraccion_valida`).
- `datos/puntos_validacion_sau.csv`: puntos fotointerpretados tras la revisión de errores.
- `resultados/`: capturas de mapas y gráficas, y salidas del script 4 (`estado_agua_sau`, `composite_minimo_rgb`, `perimetros_agua_sau`).
- Assets de GEE (compartidos en lectura): `projects/apait-509809/assets/serie_agua_sau` y `projects/apait-509809/assets/aca_sau`.

### Enlaces a los scripts en GEE

- Script 1: *(pendiente: pegar enlace de GEE)*
- Script 2: *(pendiente: pegar enlace de GEE)*
- Script 3: *(pendiente: pegar enlace de GEE)*
- Script 4: *(pendiente: pegar enlace de GEE)*

## Parámetros finales

| Parámetro | Valor |
|---|---|
| `FECHA_MAX` | 2020-07-11 |
| `FECHA_MIN` | 2024-02-11 |
| `UMBRAL_MNDWI` | 0 |
| `RECUP_FRAC` | 0,80 |
| `FACTOR_ATIPICO` / `VENTANA_DIAS` | 0,85 / 20 días |
| `ESCALA` / `ESCALA_SERIE` | 20 m / 30 m |
| CRS de exportación | EPSG:25831 |

## Limitaciones

- La zona de análisis es la extensión máxima histórica de JRC (1984–2021): no detecta agua fuera de ella.
- La serie a 30 m y los mapas a 20 m dan cifras ligeramente distintas; las cifras de resultados son las de la serie (30 m).
- La validación usa 80 puntos y no evalúa los píxeles mezclados del borde, por lo que la exactitud de 1,00 es optimista.
- La relación superficie–volumen depende de la batimetría del vaso; es casi lineal, pero con más dispersión a niveles altos.
- El filtro de atípicos elimina fechas con nubes finas, pero también puede eliminar variaciones reales muy bruscas.

## Fuentes

- Sentinel-2 L2A y Cloud Score+: Copernicus / ESA / Google Earth Engine.
- JRC Global Surface Water (Pekel et al., 2016, *Nature*): `JRC/GSW1_4`.
- MNDWI: Xu, H. (2006), *International Journal of Remote Sensing*, 27(14).
- Otsu, N. (1979), *IEEE Transactions on Systems, Man, and Cybernetics*.
- Volúmenes embalsados: Agència Catalana de l'Aigua.
