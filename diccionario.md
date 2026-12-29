# Diccionario de datos

- **Archivo original:** `datos/originales/HOMICIDIO_20261123.csv` (sin modificar).
- **Archivo limpio:** `datos/limpios/HOMICIDIOS_limpio.csv` (mismos 27.801 registros; formatos normalizados).
- **Fuente y fecha de descarga:** [datos.gov.co – HOMICIDIO](https://www.datos.gov.co/Seguridad-y-Defensa/HOMICIDIO/m8fd-ahd9/about_data), 23 de noviembre de 2026.
- **Cada fila es:** un hecho, no una víctima. Cada hecho tiene al menos una víctima; cuántas, se lee en `CANTIDAD`.
- **Filas en la muestra:** 27.801, del 1 de noviembre de 2024 al 31 de octubre de 2026.
- **Clave:** la fuente no trae un identificador único del hecho. Por eso las filas idénticas a otra se conservan: pueden ser hechos distintos con los mismos atributos.
- **Valores vacíos:** ninguna de las 11 columnas tiene valores vacíos en esta muestra.

| Columna | Qué significa | Tipo y formato | Valores observados |
|---|---|---|---|
| `FECHA HECHO` | Fecha en que ocurrió el hecho. | Fecha. Original: DD/MM/AAAA. Base limpia: AAAA-MM-DD. | Del 2024-11-02 al 2026-10-31. |
| `COD_DEPTO` | Código DIVIPOLA del departamento. | Número. En el original viene como texto con ceros a la izquierda («08»); en la base limpia es entero (8). | 33 códigos. |
| `DEPARTAMENTO` | Nombre oficial del departamento o distrito. | Texto en mayúsculas. | 33 valores (32 departamentos y Bogotá D.C.). |
| `COD_MUNI` | Código DIVIPOLA del municipio. | Número. En el original viene como texto con ceros a la izquierda («08758»); en la base limpia es entero (8758). | 904 códigos distintos. |
| `MUNICIPIO` | Nombre del municipio o distrito donde ocurrió el hecho. | Texto en mayúsculas. | 845 nombres distintos. La base tiene 845 nombres para 904 códigos; esa diferencia quedó sin resolver en el proyecto. |
| `ZONA` | Zona donde ocurrió el hecho. | Texto en mayúsculas. | `URBANA` y `RURAL`. |
| `SEXO` | Sexo registrado de la víctima. | Texto en mayúsculas. | `MASCULINO`, `FEMENINO` y `SIN ESTABLECER` (1 registro). |
| `ARMA MEDIO` | Arma, objeto o medio empleado para causar la muerte. | Texto en mayúsculas. | `ARMA DE FUEGO`, `ARMA BLANCA / CORTOPUNZANTE`, `CONTUNDENTES`, `ARTEFACTO EXPLOSIVO/CARGA DINAMITA`, `DRON / EXPLOSIVO`. |
| ` MODALIDAD PRESUNTA` | Circunstancia o modalidad presunta del homicidio según el reporte inicial de la autoridad. En el CSV el nombre de la columna lleva un espacio inicial; en SQL va entre comillas. | Texto en mayúsculas. | 25 categorías: `SICARIATO`, `RIÑAS`, `ATACADOS POR GAO O GAO-R`, `ATRACO`, `POR ESTABLECER`, `SIGNOS DE VIOLENCIA FISICA (TORTURA)`, `VIOLENCIA INTRAFAMILIAR`, `ENFRENTAMIENTO ENTRE SUBVERSIVOS`, `RIÑA ENTRE COMPAÑEROS PERMANENTES`, `ENFRENTAMIENTO ENTRE CRIMEN ORGANIZADO`, `ENFRENTAMIENTO ENTRE DELINCUENCIA ORGANIZADA`, `TERRORISMO`, `ENFRENTAMIENTO ENTRE DELINCUENCIA COMUN`, `ENFRENTAMIENTO ELN-CRIMEN ORGANIZADO`, `DESMEMBRAMIENTO`, `LINCHAMIENTO`, `RIÑA O CONFLICTO ENTRE PANDILLAS`, `VIOLENCIA SEXUAL`, `RIÑA ENTRE HERMANOS`, `SECUESTRO`, `ENFRENTAMIENTO FARC-CRIMEN ORGANIZADO`, `RIÑA ENTRE ESPOSOS`, `RIÑA ENTRE HIJO-PADRE`, `RIÑA HIJO-MADRE`, `PROTESTA SOCIAL`. |
| `SPOA_CARACTERIZACION` | Tipificación del hecho en el Sistema Penal Oral Acusatorio. | Texto en mayúsculas. | `HOMICIDIO INTENCIONAL O CON DOLO` (27.494 filas) y `FEMINICIDIO` (307). |
| `CANTIDAD` | Número de víctimas del hecho. Es la columna que se suma para contar víctimas. | Entero positivo. | De 1 a 38; 27.998 víctimas en total; 137 hechos registran más de una víctima. |

**Nota:** la base limpia no cambia el contenido de las filas: convierte formatos (fecha, códigos numéricos) y estandariza la escritura de `MODALIDAD PRESUNTA` (se quita la tilde en `SIGNOS DE VIOLENCIA FISICA (TORTURA)`, 412 filas). Las reglas completas están en `datos/limpios/README.md`.
