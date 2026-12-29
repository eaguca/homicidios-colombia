## Datos limpios

Esta carpeta contiene el archivo `HOMICIDIOS_limpio.csv`, con los datos limpios: se parte de `datos/originales/HOMICIDIO_20261123.csv` y se corrigen formatos y escritura, sin quitar filas.

**Filas repetidas:** las 4.276 filas idénticas a otra se conservan. La fuente no tiene un identificador único del hecho y dos filas con los mismos atributos pueden ser hechos distintos; por eso no se eliminan ni se tratan como duplicados.

| Regla | Filas afectadas | Acción | Motivo | Antes | Después |
|---|---:|---|---|---:|---:|
| Filas idénticas a otra | 4.276 | conservar | La fuente no tiene llave única; pueden ser hechos distintos con los mismos atributos | 27.801 | 27.801 |
| Unificar escritura de DEPARTAMENTO | 0 | corregir | El mismo valor estaba escrito de varias formas | 27.801 | 27.801 |
| Unificar escritura de MUNICIPIO | 0 | corregir | El mismo valor estaba escrito de varias formas | 27.801 | 27.801 |
| Unificar escritura de ZONA | 0 | corregir | El mismo valor estaba escrito de varias formas | 27.801 | 27.801 |
| Unificar escritura de SEXO | 0 | corregir | El mismo valor estaba escrito de varias formas | 27.801 | 27.801 |
| Unificar escritura de ARMA MEDIO | 0 | corregir | El mismo valor estaba escrito de varias formas | 27.801 | 27.801 |
| Unificar escritura de MODALIDAD PRESUNTA | 0 | corregir | El mismo valor estaba escrito de varias formas | 27.801 | 27.801 |
| Unificar escritura de SPOA_CARACTERIZACION | 0 | corregir | El mismo valor estaba escrito de varias formas | 27.801 | 27.801 |
| Fecha imposible | 0 | revisar | La fecha no existe (mes 13); no se inventa | 27.801 | 27.801 |
| Código de departamento no numérico | 0 | revisar | El código del departamento está en letras; no se adivina | 27.801 | 27.801 |
| Código de municipio no numérico | 0 | revisar | El código del municipio está en letras; no se adivina | 27.801 | 27.801 |
| Cantidad de víctimas no numérico | 0 | revisar | La cantidad de víctimas está en letras; no se adivina | 27.801 | 27.801 |
| Reemplazar en MODALIDAD PRESUNTA: SIGNOS DE VIOLENCIA FÍSICA (TORTURA) -> SIGNOS DE VIOLENCIA FISICA (TORTURA) | 412 | corregir | Estandarizar nombres eliminando tildes | 27.801 | 27.801 |

Además, en la base limpia la fecha `FECHA HECHO` está en formato AAAA-MM-DD y las columnas de códigos y `CANTIDAD` están como número.

**Número de filas totales:** 27.801

**Número de filas en la vista de análisis (01/11/2025 - 31/10/2026):** 13.879
