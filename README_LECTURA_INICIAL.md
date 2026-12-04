# Lectura inicial · cómo usar este repositorio

**Integrantes** · Luciano Silva Placencia y Cristóbal Valenzuela Quilodrán
**Curso** · Machine Learning y Business Intelligence, Ingeniería Industrial, Universidad de Concepción

## 1. Qué hay aquí

Este repositorio contiene nuestro trabajo final. Estudiamos dos casos con el mismo método:

- **Olist (Brasil):** qué pedidos tienen más riesgo de llegar tarde.
- **DTPM, Unidad 3 (Chile):** qué pasadas de bus tienen más riesgo de pasar atrasadas por un paradero de control.

## 2. Por dónde empezar

1. **Este documento**, para saber cómo está organizado el repositorio.
2. **`README_FINAL.md`**, con la historia del trabajo, las decisiones, las fechas y las cifras.
3. **`GUIA_DE_CARPETAS.md`**, que explica qué hay dentro de cada carpeta.
4. **`presentacion_Final .html`**, la presentación que expusimos. Se abre con doble clic en cualquier navegador. El nombre tiene un espacio antes de `.html`.

## 3. Por qué hay archivos zip

GitHub no acepta archivos de más de 25 MB subidos desde la página web. Por eso subimos cada carpeta comprimida en un zip, y las dos más grandes las dividimos en dos partes.

| Zip | Carpeta que se forma | Qué contiene |
| --- | --- | --- |
| `entrega_final_1.zip` | `entrega_final/` | Caso DTPM: código, pruebas, documentos, resultados, modelos y tablero |
| `entrega_final_2.zip` | `entrega_final/` | Caso DTPM: parte de los datos, entre ellos las predicciones que usa el tablero |
| `archive_1.zip` | `archive/` | Datos originales de Olist (5 de los 9 archivos CSV) |
| `archive_2.zip` | `archive/` | Datos originales de Olist (los otros 4 archivos CSV) |
| `olist_mensual.zip` | `olist_mensual/` | Caso Olist: código, datos procesados, resultados y el código de la presentación |
| `modal_calibracion.zip` | `modal_calibracion/` | Búsqueda de hiperparámetros hecha en la plataforma Modal |
| `avance.zip` | `avance/` | Material de la presentación de avance de octubre |
| `presentacion_html.zip` | `presentacion_html/` | Plantilla visual de la presentación |

## 4. Cómo armar la carpeta a mano

1. Descargamos el repositorio con el botón verde **Code → Download ZIP** y lo descomprimimos.
2. Creamos una carpeta nueva llamada `Entrega`.
3. Copiamos dentro de `Entrega` los cuatro archivos sueltos: `README_FINAL.md`, `GUIA_DE_CARPETAS.md`, `README_LECTURA_INICIAL.md` y `presentacion_Final .html`.
4. Descomprimimos los 8 zip dentro de `Entrega`, todos en el mismo lugar. Las dos partes de `entrega_final` se juntan solas en una carpeta, y lo mismo pasa con las dos de `archive`.
5. Si aparece una carpeta `__MACOSX`, la borramos: la crea el Mac al comprimir y no contiene nada útil.

Las carpetas deben quedar una al lado de la otra, porque los programas se buscan entre sí con rutas relativas:

```text
Entrega/
├── README_LECTURA_INICIAL.md
├── README_FINAL.md
├── GUIA_DE_CARPETAS.md
├── presentacion_Final .html
├── archive/
├── avance/
├── entrega_final/
├── modal_calibracion/
├── olist_mensual/
└── presentacion_html/
```

## 5. Qué no viene en los zip y por qué

Los datos completos de DTPM pesan cerca de 600 MB y no caben en el repositorio. Por eso no incluimos:

- **Los 47 archivos Excel originales del DTPM** (2022 a 2025; octubre de 2025 no fue publicado). Se descargan de nuevo desde la página del DTPM con nuestro propio código.
- **Los archivos intermedios** que el código calcula a partir de esos Excel: 47 archivos mensuales, la base analítica y las 30 predicciones de la validación mensual.

Con lo que sí viene se pueden revisar todas las cifras, todos los gráficos y la presentación, y abrir el tablero. Los datos faltantes solo se necesitan para volver a ejecutar el caso DTPM desde cero. La sección 6 trae instrucciones para que una IA los recupere.

## 6. Archivos que no son de la entrega

`README.md` y `Analisis.ipynb` son del inicio del repositorio, de hace dos meses. No forman parte de la entrega final y no van dentro de la carpeta `Entrega`.

## 7. Instrucciones para una IA que arme la carpeta completa

Para obtener la carpeta completa, incluidos los datos de DTPM, se puede copiar el texto siguiente en un asistente de IA que pueda ejecutar comandos en el computador, como Claude Code o Codex. El proceso descarga varios cientos de MB y recalcula la validación mensual, así que puede tomar un buen rato.

```text
Necesito que armes en mi computador la carpeta "Entrega" de un trabajo de Machine Learning, tal como la tenemos nosotros. Sigue estos pasos en orden y no te saltes las verificaciones.

1. Descarga el repositorio:
   git clone https://github.com/Lucianosp6/Trabajo-ML.git

2. Crea una carpeta "Entrega" al lado del repositorio clonado. Copia dentro estos cuatro archivos, sin cambiarles el nombre:
   README_FINAL.md, GUIA_DE_CARPETAS.md, README_LECTURA_INICIAL.md y "presentacion_Final .html".
   Ojo: el último tiene un espacio antes de ".html". NO copies README.md ni Analisis.ipynb, que no son de la entrega.

3. Descomprime los 8 zip dentro de "Entrega", todos en la misma carpeta y conservando las fechas de los archivos:
   entrega_final_1.zip, entrega_final_2.zip, archive_1.zip, archive_2.zip, olist_mensual.zip,
   modal_calibracion.zip, avance.zip y presentacion_html.zip.
   Las dos partes de entrega_final y las dos de archive forman una sola carpeta cada una. Después borra las carpetas "__MACOSX".

4. Comprueba la estructura. "Entrega" debe tener los 4 archivos del paso 2 y 6 carpetas:
   archive/ (con 9 archivos CSV), avance/, entrega_final/, modal_calibracion/, olist_mensual/ y presentacion_html/.

5. Crea un entorno virtual de Python 3 e instala las dependencias:
   pip install -r Entrega/entrega_final/requirements.txt

6. Antes de seguir, guarda una suma de verificación (SHA-256) de todos los archivos de
   Entrega/entrega_final/reports/ y Entrega/entrega_final/models/. Al final deben quedar idénticos.

7. Faltan los datos grandes de DTPM. Los scripts que los generan también reescriben resultados, así que NO los ejecutes dentro de "Entrega".
   Haz una copia aparte: copia Entrega/entrega_final a una carpeta nueva Entrega_tmp/entrega_final, fuera de "Entrega".
   Desde Entrega_tmp/entrega_final ejecuta, en este orden:
     python -m src.ingest --unidad U3 --desde 2022-01 --hasta 2025-12
     python -m src.paraderos --unidad U3
     python -m src.features
     python -m src.walkforward
   El primero descarga los Excel desde dtpm.cl y crea un archivo parquet por mes. Octubre de 2025 no está publicado: es normal que falte.
   El último recalcula las 30 rondas de la validación mensual y es el más lento.

8. Verifica los archivos descargados. Para cada Excel en Entrega_tmp/entrega_final/data/raw/dtpm/U3/, calcula su SHA-256 y compáralo
   con la columna "sha256" de la fila del mismo mes en el manifiesto ORIGINAL: Entrega/entrega_final/reports/manifest_dtpm.csv
   (no uses el de la copia, porque el script lo reescribe). Si alguno no coincide, anótalo: puede que el DTPM haya republicado ese archivo.

9. Copia a Entrega/entrega_final/ SOLO estos datos de la copia, respetando las mismas rutas:
     data/raw/dtpm/U3/                         (47 archivos Excel)
     data/processed/dtpm_U3_*.parquet          (47 archivos)
     data/processed/base_analitica_U3.parquet  (1 archivo)
     data/processed/wf/                        (30 archivos)
   No copies nada más: ni reports/, ni models/, ni ningún otro archivo. Después borra Entrega_tmp/.

10. Verificación final:
    - Los conteos del paso 9 son 47, 47, 1 y 30.
    - Las sumas de verificación de reports/ y models/ son idénticas a las del paso 6.
    - Desde Entrega/entrega_final: python -m pytest tests  (deben pasar 10 tests).
    - Desde Entrega/olist_mensual: python -m pytest tests  (deben pasar 4 tests).
    - Desde Entrega/entrega_final: streamlit run app/streamlit_app.py abre el tablero con las dos bases.

Reglas:
- No modifiques, renombres ni borres ningún archivo que venga en los zip.
- No ejecutes src.final_test, nada dentro de Pruebas/, ajuste_hiperparametros, salida_auxiliar, modal_calibracion ni presentacion/construir.py: reescriben resultados que deben quedar como están.
- Los parquet regenerados pueden no ser idénticos byte a byte a los nuestros, y las predicciones de la red neuronal pueden variar levemente. Eso es esperable y está explicado en README_FINAL.md.
- Al terminar, dame un resumen: qué hiciste, cuántos archivos quedaron en cada carpeta, si las huellas del paso 8 coincidieron y cualquier diferencia o error que encontraste.
```
