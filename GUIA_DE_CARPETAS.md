# Guía de contenidos de la carpeta de entrega

**Integrantes** · Luciano Silva Placencia y Cristóbal Valenzuela Quilodrán  
**Curso** · Machine Learning y Business Intelligence, Ingeniería Industrial, Universidad de Concepción

Esta guía describe qué contiene cada archivo y cada carpeta de la entrega. El documento principal es `README_FINAL.md`: allí explicamos el historial del trabajo, las decisiones, la cronología con su archivo de respaldo y las cifras de cada corrida. Esta guía sirve para ubicar rápidamente el material.

## Resumen

La entrega reúne dos casos que comparten el mismo diseño de evaluación temporal (entrenamiento mensual, sin usar información del futuro):

- **Olist (Brasil):** riesgo de que un pedido llegue después de la fecha prometida. Es el caso principal de la presentación final.
- **DTPM, Unidad 3 (Chile):** riesgo de que una pasada de bus por un paradero de control supere la tolerancia de atraso. Es la aplicación con datos chilenos.

## Archivos en la raíz

| Archivo | Contenido |
| --- | --- |
| `README_FINAL.md` | Documento solicitado por los profesores: historial desde el avance, decisiones, cronología con archivos de respaldo, resultados presentados, evidencia de cumplimiento de objetivos y modo de ejecución. |
| `GUIA_DE_CARPETAS.md` | Este documento. |
| `presentacion_Final .html` | Presentación que expusimos el 3 de diciembre de 2026. Es un archivo único que se abre en el navegador. Incluye los anexos A–E. |

## Carpetas

### `entrega_final/` · caso DTPM (Chile)

Flujo completo con los datos del Reporte de Desfases de la Unidad 3 del DTPM, para 2022–2025.

| Elemento | Contenido |
| --- | --- |
| `README.md` y `BITACORA.md` | Historial de versiones del repositorio y registro diario de la entrega final. |
| `config.yaml` | Decisiones del flujo en un solo lugar (periodos, panel de paraderos, modelos). |
| `requirements.txt` | Dependencias de Python. |
| `src/` | Código del flujo: `ingest.py` (descarga y lectura mensual), `paraderos.py` (panel fijo de paraderos), `features.py` (base analítica y variables), `models.py` (Dummy, regresión logística, HistGradientBoosting y red neuronal), `walkforward.py` (validación mensual de 30 rondas), `final_test.py` (test de 2025 con el modelo congelado), `evaluate.py` (métricas), `monitor.py` (monitoreo con PSI), `profile_months.py` y `build_diccionario.py` (perfiles y diccionario de datos). |
| `tests/` | Pruebas automáticas de fuga de información, de historia disponible (meses hasta m − 2) y del panel de paraderos. |
| `app/streamlit_app.py` | Prototipo de tablero en Streamlit para las dos bases: tablero mensual, ranking de riesgo y salud del modelo. |
| `docs/` | Informe (`informe_final.md`), diccionario de atributos (`diccionario_dtpm.html`), propuestas de fuentes de datos (`propuesta_dtpm.md`, `propuesta_scl.md`, `fuentes_candidatas.md`), plan de implementación y guía de apoyo para interpretaciones. |
| `reports/` | Resultados en CSV y figuras: validación mensual (`walkforward_*`), test de 2025 (`test2025_*`), monitoreo, base analítica por mes, perfil de los datos, métricas de cada ronda mensual (`wf/`), manifiesto con la huella SHA-256 de cada archivo descargado (`manifest_dtpm.csv`) y `archivo_2018_2026/` con los resúmenes del periodo completo. |
| `data/` | `raw/` con los archivos originales descargados (DTPM U3 y la base SCL de evaluación) y `processed/` con un parquet por mes, la base analítica y las predicciones del test. |
| `models/` | Una carpeta por mes con su `meta.json`, las redes neuronales de cada ronda mensual (`wf/`) y el modelo final congelado (`final/`). |
| `presentacion/` | Primera presentación, construida solo con DTPM (`presentacion_final.html` y su script `construir.py`). No es la versión que expusimos. |
| `Pruebas/` | Pruebas de mejora A–D evaluadas sobre 2025 (ver más abajo). |

#### `entrega_final/Pruebas/` · pruebas de mejora

Cada subcarpeta tiene su `README.md`, su script `correr.py` y sus `resultados/`.

| Carpeta | Qué prueba |
| --- | --- |
| `A_reentrenamiento_2025/` | Reentrenar cada mes durante 2025: ventana creciente y ventana móvil de doce meses. |
| `B_variables/` | Variables nuevas: historial más desagregado, intervalos entre pasadas, calendario escolar y un escenario exploratorio con lluvia. |
| `C_modelo/` | Cantidad de datos, búsqueda acotada de hiperparámetros y combinación de modelos. |
| `D_calibracion/` | Calibración de probabilidades: intercepto, Platt e isotónica. |

Los archivos comunes son `comun.py` (utilidades compartidas), `comparar.py`, `resultados_todas.csv` (registro de todas las variantes), `comparacion.csv` y `comparacion_ap.png`. Las predicciones y los modelos intermedios de estas pruebas no se incluyen, porque el código los vuelve a generar.

### `olist_mensual/` · caso Olist (Brasil)

Flujo mensual de Olist con los mismos cuatro tipos de modelos que DTPM.

| Elemento | Contenido |
| --- | --- |
| `README.md` y `config.yaml` | Descripción y parámetros del flujo (población, etiqueta, periodos de validación y de prueba). |
| `src/` | `datos.py` (integración de las nueve tablas y construcción de la etiqueta y las 26 variables), `modelos.py`, `mensual.py` (validación mensual de diez rondas y test de mayo–agosto de 2018), `reporte.py` (reporte en HTML). |
| `tests/test_fuga.py` | Pruebas de fuga de información. |
| `reports/` | Resultados de la ejecución mensual de referencia (CSV y JSON) y `resultados_olist_mensual.html`. |
| `data/` | Base procesada de pedidos y predicciones de validación y de test. |
| `ajuste_hiperparametros/` | Búsqueda de hiperparámetros en la validación y evaluación única del test. De aquí salen las cifras de Olist que mostramos en el cuerpo de la presentación. |
| `salida_auxiliar/` | Comparación de la red neuronal con una y con dos salidas (anexo D de la presentación). |
| `presentacion/` | Código que genera la presentación: `diagnostico.py` y `diagnostico.json` (diagnóstico del AP bajo), `construir.py` y `explicativo.py` (construyen el HTML a partir de los CSV y JSON del proyecto) y `capturas_dashboard/` (capturas del tablero usadas en la lámina de la demostración). |

### `modal_calibracion/` · búsqueda aleatoria en Modal

Búsqueda de hiperparámetros ampliada (136 pruebas, en ambas bases), ejecutada en la plataforma de cómputo Modal y presentada en el anexo C.

| Elemento | Contenido |
| --- | --- |
| `README.md` | Diseño de la búsqueda, rangos y modo de uso. |
| `espacio.py` y `pruebas.json` | Espacio de búsqueda y lista fija de las 136 pruebas. |
| `calibrar_modal.py` | Aplicación que lanza las pruebas en Modal. |
| `local.py` | Ejecuta pruebas en el computador, sin Modal. |
| `empaquetar.py` | Prepara el paquete que se envía a Modal. |
| `nucleo/` | Código de los dos proyectos y `prueba.py`, que evalúa una configuración. |
| `datos/` | Datos de validación enviados a Modal (sin el periodo de prueba). |
| `resultados/` | Resultado de cada prueba en JSON (y en `rapido/` las pruebas rápidas de control), `resumen.csv` y `elegidos.json` con la configuración elegida por base y modelo. |
| `elegir.py` | Elige la mejor configuración con la validación. |
| `evaluar_test_local.py` | Evalúa una sola vez el test con las configuraciones elegidas. |
| `test_local/` | Resultados de esa evaluación (`metricas_test.csv` y `resumen_test.csv`) y la verificación de que se reproducen las cifras guardadas. |
| `PROMPT_COMPANERO.md` | Instrucciones que usamos para ejecutar la búsqueda en Modal desde otro computador. |

### `presentacion_html/` · plantilla visual

Plantilla de la presentación del avance (diseño, fuentes e imágenes) que reutilizamos para construir la presentación final. Contiene `base_plantilla.html`, `presentacion_avance.html`, `fonts/` y `media/`.

### `avance/` · respaldo de la presentación de avance (octubre de 2026)

Archivos de la etapa de avance con Olist, citados en la sección 1 de `README_FINAL.md`.

| Elemento | Contenido |
| --- | --- |
| `LEEME_traspaso.md` | Descripción del traspaso, huellas SHA-256 y conteos de las cuatro rondas. |
| `Modificaciones_plan_Olist.md`, `Plan_implementacion_Trabajo_1_Olist.md` y `Plan_implementacion_Avance_Trabajo_1_Olist.md` | Revisión del plan inicial, plan general del trabajo y plan específico del avance. |
| `notebooks/Trabajo_1_Olist.ipynb` | Notebook consolidado del avance, con sus salidas. |
| `Avance_Trabajo_1_Olist.html` y `Avance_ML_Silva_Valenzuela.html` | Presentación del avance: versión con portada del 7 de octubre y versión con portada del 8 de octubre. |
| `presentaciones/` | Guion de la exposición del avance. |
| `reports/` | Registro del commit `92165d2`, corrección del experimento, validación temporal, verificación de la reconstrucción, migración del plan, unión de notebooks y particiones de las cuatro rondas. |
| `Instrucciones_Presentacion_Avance.pdf` y `Trabajo BIML 2026-1.pdf` | Pauta del avance y enunciado del trabajo semestral. |

### `archive/` · datos originales de Olist

Los nueve archivos CSV del *Brazilian E-Commerce Public Dataset by Olist* (Kaggle): pedidos, clientes, ítems, pagos, productos, vendedores, geolocalización, reseñas y traducción de categorías. Son de solo lectura y `olist_mensual/config.yaml` los lee desde esta carpeta.

## Cómo seguir la lectura

1. `README_FINAL.md`, para el historial, las decisiones y las cifras.
2. `presentacion_Final .html`, para lo que expusimos.
3. `entrega_final/` y `olist_mensual/`, para el código y los resultados de cada caso.
4. `modal_calibracion/` y `entrega_final/Pruebas/`, para los experimentos adicionales.

Los comandos para reproducir cada flujo están al final de `README_FINAL.md`, en la sección «Contenido de `Entrega/` y ejecución».
