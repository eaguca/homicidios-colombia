# Caracterización de los homicidios en Colombia (noviembre 2025 – octubre 2026)

Análisis de los homicidios registrados en Colombia entre el 1 de noviembre de 2025 y el 31 de octubre de 2026 con datos públicos del Ministerio de Defensa Nacional (MinDefensa). El tablero responde dónde y cuándo ocurrieron, cómo cambiaron frente al periodo anterior y cómo se distribuyen por zona, sexo, arma y modalidad presunta.

Equipo E1 · Análisis de Datos Básico (Capa 2) · EstudIA 2026  
Coordinación del proyecto: Esteban Agudelo

## Resultado principal

Entre noviembre de 2025 y octubre de 2026 se registraron **13.994 víctimas** de homicidio en **13.879 hechos** en Colombia. Frente al mismo periodo del año anterior (14.004 víctimas en 13.922 hechos), la cifra nacional bajó 10 víctimas (−0,07 %). El cambio se concentra en la zona rural, que subió 2,54 %, mientras la urbana bajó 1,42 %.

| Indicador | Nov 2024 – Oct 2025 | Nov 2025 – Oct 2026 | Variación |
|---|---:|---:|---:|
| Víctimas | 14.004 | 13.994 | −10 (−0,07 %) |
| Zona urbana | 9.239 | 9.108 | −131 (−1,42 %) |
| Zona rural | 4.765 | 4.886 | +121 (+2,54 %) |

**Dónde y cómo:**

- La zona urbana concentra el 65,1 % de las víctimas (9.108) y la rural el 34,9 % (4.886).
- Los municipios con más víctimas son Cali (1.155; 8,3 %), Bogotá D.C. (1.104; 7,9 %), Barranquilla (572; 4,1 %), Soledad (317; 2,3 %) y Cúcuta (312; 2,2 %). Entre los cinco suman el 24,7 % del total nacional (3.460 víctimas).
- Por departamento lideran Valle del Cauca (2.452; 17,5 %), Antioquia (1.729; 12,4 %) y Atlántico (1.202; 8,6 %).
- El 78,7 % de las víctimas (11.017) fue por arma de fuego; el 16,2 % (2.265), por arma blanca o cortopunzante.
- Por modalidad presunta, el sicariato concentra el 54,0 % (7.562 víctimas), seguido de riñas (16,6 %; 2.330) y ataques de GAO o GAO-R (15,5 %; 2.164).
- El 92,5 % de las víctimas eran hombres (12.940) y el 7,5 % mujeres (1.054).

Cifras calculadas sobre la base limpia (`datos/limpios/HOMICIDIOS_limpio.csv`), filtrando `FECHA HECHO` del 1/11/2025 al 31/10/2026 (y del 1/11/2024 al 31/10/2025 para la comparación) y sumando `CANTIDAD`.

## Datos

- **Fuente:** Ministerio de Defensa Nacional (MinDefensa), conjunto de datos [HOMICIDIO](https://www.datos.gov.co/Seguridad-y-Defensa/HOMICIDIO/m8fd-ahd9/about_data) en datos.gov.co.
- **Descarga:** 23 de noviembre de 2026, con filtro del 1 de noviembre de 2024 al 31 de octubre de 2026: **27.801 filas** (`datos/originales/HOMICIDIO_20261123.csv`, sin modificar).
- **Qué es una fila:** un hecho; cada hecho tiene al menos una víctima. El número de víctimas es la suma de `CANTIDAD`, no el número de filas.
- **Periodo de análisis:** 1 de noviembre de 2025 – 31 de octubre de 2026. El periodo anterior (1 de noviembre de 2024 – 31 de octubre de 2025) se usa para la variación.
- **Diccionario de columnas:** [`diccionario.md`](diccionario.md).

## Limpieza y calidad de los datos

La base limpia conserva las **27.801 filas** originales: no se eliminó ninguna. Las filas idénticas a otra se conservan porque la fuente no tiene un identificador único del hecho y dos filas con los mismos atributos pueden ser hechos distintos. Hay **4.276 filas idénticas a otra** (15,4 %), documentadas como límite. La vista de análisis (nov 2025 – oct 2026) tiene 13.879 hechos y 13.994 víctimas; la del periodo anterior, 13.922 hechos y 14.004 víctimas.

- Se convirtieron las fechas a formato AAAA-MM-DD, los códigos a número y se estandarizó la escritura de una categoría de modalidad (412 filas). No hay fechas imposibles, códigos no numéricos ni campos vacíos; 0 filas enviadas a revisión.
- Controles con SQL: los 12 meses están completos en ambos periodos; los filtros por `MUNICIPIO` y por `COD_MUNI` coinciden; los grupos por zona suman el total.
- **Límite:** como la fuente no trae un identificador único del hecho, no es posible distinguir una fila repetida de dos hechos distintos con los mismos atributos. Por eso no se elimina ninguna fila y cada registro cuenta como un hecho.

## Indicadores

Los indicadores se calculan por municipio sobre la vista de análisis:

- **Total de víctimas:** suma de `CANTIDAD` de los hechos del municipio.
- **Participación sobre el total nacional:** víctimas del municipio ÷ total nacional × 100.
- **Variación frente al periodo anterior:** (víctimas del periodo actual − víctimas del periodo anterior) ÷ víctimas del periodo anterior × 100.

El indicador principal cuenta víctimas, no filas: en el periodo de estudio 71 hechos registraron más de una víctima; por eso las víctimas (13.994) superan a los hechos (13.879).

## Tablero

[`tablero/tablero_homicidios_v2.pbix`](tablero/tablero_homicidios_v2.pbix) (Power BI Desktop), con dos páginas, **2025** y **2026**. Incluye filtros por fecha, departamento, municipio, sexo, arma y modalidad; tarjetas de resumen; línea mensual; barras por departamento, zona, sexo y modalidad; y pastel por arma.

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `datos/originales/` | Archivo descargado de MinDefensa, sin modificar, y su README con fuente y fecha |
| `datos/limpios/` | Base limpia y README con las reglas aplicadas y el conteo de filas |
| `consultas/` | Consultas SQL: exploración, resumen por zona y controles de calidad |
| `notebooks/` | Cuadernos de Google Colab: consultas, limpieza e indicadores |
| `tablero/` | Tablero `tablero_homicidios_v2.pbix` |
| [`diccionario.md`](diccionario.md) | Significado de cada columna |
| [`CHANGELOG.md`](CHANGELOG.md) | Bitácora de cambios y uso de IA |

## Cómo reproducirlo

1. Parte de `datos/originales/HOMICIDIO_20261123.csv`; ese archivo no se modifica.
2. Ejecuta los cuadernos de `notebooks/` en orden (se corrieron en Google Colab; usan pandas y DuckDB para SQL). `02_limpieza.ipynb` normaliza formatos y genera la base limpia sin quitar filas.
3. Para recalcular las cifras, filtra la base limpia entre el 1/11/2025 y el 31/10/2026 y suma `CANTIDAD`; repite con el periodo anterior para la variación.
4. Abre `tablero/tablero_homicidios_v2.pbix` en Power BI Desktop.

---

Proyecto desarrollado en EstudIA · Capa 2 · Análisis de Datos.
