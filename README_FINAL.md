# Trabajo semestral de Machine Learning y Business Intelligence

**Integrantes** · Luciano Silva Placencia y Cristóbal Valenzuela Quilodrán
**Curso** · Machine Learning y Business Intelligence.

Desarrollamos un flujo de análisis y clasificación para priorizar eventos con riesgo de atraso a partir de la información disponible antes de que ocurrieran. En la presentación final nos centramos en los pedidos de Olist y mostramos una aplicación con datos chilenos del Directorio de Transporte Público Metropolitano (DTPM). Los dos casos comparten el diseño de evaluación temporal y el prototipo de inteligencia de negocios (BI). Cada uno tiene su propia unidad de análisis y su propia definición de atraso.

## Historial de avances y decisiones

### 1. Presentación de avance con Olist · Octubre de 2026

**Pregunta y producto propuesto.** Planteamos la pregunta «¿Qué pedidos de Olist presentan mayor riesgo de entrega tardía usando la información disponible al aprobarlos?». La formulamos como una clasificación binaria, con un puntaje para que un equipo de operaciones o logística pudiera priorizar el seguimiento. Propusimos como producto mínimo viable una consulta de riesgo y prioridad por pedido, junto con un tablero histórico de conteos y tasas observadas de atraso por periodo y segmento.

**Organización del avance.** Elaboramos un plan general para la entrega semestral y un plan específico para la presentación de avance. En esa etapa priorizamos la definición del problema, el primer análisis descriptivo, la validación propuesta y su aplicación en inteligencia de negocios. El notebook reunió la revisión del avance y una sección histórica que conserva la ejecución original. Consolidamos la comunicación del proyecto en `Avance_Trabajo_1_Olist.html`.

#### Cronología y documentación del avance

Las rutas de esta sección son relativas a `avance/`.


| Fecha de trabajo o de registro                      | Hito                                                                                                                                                                                                                                                         | Archivo o registro de respaldo                                                                                                                    |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 3 de octubre de 2026 · fecha del archivo           | Documentamos la revisión del plan inicial. Precisamos el alcance para pedidos entregados, la construcción de la etiqueta con días calendario, el supuesto de disponibilidad al aprobar y los controles de separación temporal.                           | `Modificaciones_plan_Olist.md`                                                                                                                    |
| 4 de octubre · registro de versión                | Registramos la primera implementación del flujo de Olist con la evaluación temporal revisada, la demostración y la evidencia de la corrección.                                                                                                           | Commit `92165d2` de `Trabajo 1 ML/` y `reports/correccion_experimento.json`                                                                       |
| 5 de octubre · actualización del plan general     | Documentamos la selección explícita de columnas y comprobamos la reconstrucción de la base y la conciliación de las reseñas. Mantuvimos las particiones, los parámetros y los resultados congelados.                                                   | `Plan_implementacion_Trabajo_1_Olist.md`, `reports/migracion_plan_2026_10_05.json` y `reports/verificacion_reconstruccion.json`                   |
| 5 de octubre · consolidación del notebook         | Integramos la auditoría, el análisis exploratorio y el modelado en un solo notebook. Preservamos las salidas históricas y registramos la equivalencia del código y los comentarios durante la unión.                                                    | `reports/union_notebooks_2026_10_05.json` y `notebooks/Trabajo_1_Olist.ipynb`                                                                     |
| 6 de octubre · preparación del avance             | Preparamos un plan específico para la exposición, con énfasis en el problema, los descriptivos, la metodología y la herramienta de seguimiento.                                                                                                          | `Plan_implementacion_Avance_Trabajo_1_Olist.md` e `Instrucciones_Presentacion_Avance.pdf`                                                         |
| 7 de octubre · revisión metodológica             | Ratificamos las cuatro rondas y acordamos representar el mes de compra con categorías fijas. El notebook ejecutó esa revisión en desarrollo para la regresión logística y el bosque aleatorio, y añadimos una salida dedicada al balance del objetivo. | `Plan_implementacion_Avance_Trabajo_1_Olist.md`, actualización del 7 de octubre, y `notebooks/Trabajo_1_Olist.ipynb`, secciones 3 a 5 del avance |
| 7–8 de octubre · preparación de la presentación | Preparamos las láminas de Olist y el guion de exposición. La portada del HTML está fechada el 7 de octubre y la versión local del HTML y del guion quedó registrada el 8 de octubre.                                                                    | `Avance_Trabajo_1_Olist.html` (portada del 7 de octubre), `Avance_ML_Silva_Valenzuela.html` (portada del 8 de octubre, registrada el 8 de octubre a las 12:31) y `presentaciones/Guion_presentacion_final_HTML_Olist.md`                                                           |

La pauta fijaba el **15 de octubre de 2026** como fecha programada para presentar el avance. Nuestro registro consigna el **8 de octubre** como fecha de exposición. Mantenemos ambas fechas con su fuente, separadas de los hitos de preparación. [Pauta de presentación de avance](#referencias)

#### Datos, integración y calidad

- **Unidad y etiqueta.** Definimos una fila por pedido, identificada por `order_id`. Las fechas prometidas estaban registradas a medianoche, por lo que comparamos el día calendario de entrega efectiva con el día prometido. Clasificamos como sin atraso un pedido entregado el día prometido o antes. Acotamos la población a pedidos entregados con fechas válidas. De **99.441 pedidos**, quedaron **96.395 elegibles** tras excluir 2.963 pedidos no entregados, 22 sin alguna fecha requerida y 61 con entrega anterior a la aprobación.
- **Extracción e integración.** Seleccionamos las columnas necesarias de nueve archivos de valores separados por comas (CSV) dentro del archivo comprimido de origen. Las tablas corresponden a pedidos, clientes, ítems, pagos, productos, vendedores, geolocalización, reseñas y traducción de categorías. Resumimos por separado los ítems y los pagos antes de unirlos a pedidos, para conservar una fila por pedido y evitar duplicar cantidades o montos. Usamos las claves originales para relacionar clientes, vendedores y productos. Consolidamos las coordenadas por prefijo postal para calcular distancias aproximadas entre cliente y vendedores.
- **Variables derivadas.** Calculamos el plazo prometido desde la compra y el tiempo hasta la aprobación. Resumimos por pedido los importes, el peso y el volumen. Registramos la proporción de ítems sin medidas, porque las sumas solo podían incorporar los valores disponibles. Identificamos el vendedor y la categoría principal a partir del valor de los ítems. Calculamos la distancia aproximada sobre coordenadas geográficas.
- **Controles y trazabilidad.** Revisamos claves, cardinalidades de unión, faltantes, fechas y valores extremos, y conservamos los extremos válidos. Documentamos las exclusiones y verificamos que un pedido consolidado se pudiera reconstruir a partir de sus registros originales, las reglas de agregación y la huella del archivo fuente. Trabajamos las tablas como DataFrames (tablas en memoria) y la reconstrucción verificó por separado la base analítica y los resúmenes de reseñas.
- **Entradas del modelo.** Conservamos 26 predictores originales sobre plazo prometido, calendario de compra, ítems, medidas de productos, ubicación y pagos. Usamos las claves para integración y trazabilidad. Usamos la entrega real para construir la etiqueta, reservamos las reseñas posteriores para el análisis histórico y dejamos el estado final fuera de los predictores. Declaramos como un supuesto de los datos históricos la disponibilidad exacta de la promesa, los pagos y los atributos al aprobar el pedido.

#### Modelado y evaluación del avance

Mantuvimos cuatro rondas de validación con entrenamiento creciente y periodos posteriores de evaluación, definidos por la fecha de **aprobación** del pedido. En cada entrenamiento admitimos pedidos cuya entrega ya se conocía al inicio de su validación. Imputamos los faltantes numéricos con la mediana y los registramos con indicadores. Tratamos los faltantes en variables categóricas como un nivel desconocido y escalamos las variables numéricas para la regresión logística. Ajustamos las transformaciones dentro del entrenamiento de cada ronda.


| Ronda | Periodo nominal de entrenamiento | Periodo de validación     | Pedidos de entrenamiento | Pedidos de validación |
| ------- | ---------------------------------- | ---------------------------- | -------------------------: | -----------------------: |
| 1     | Enero–junio de 2017             | Julio–septiembre de 2017  |                   12.824 |                 12.206 |
| 2     | Enero–septiembre de 2017        | Octubre–diciembre de 2017 |                   24.537 |                 17.263 |
| 3     | Enero–diciembre de 2017         | Enero–febrero de 2018     |                   40.906 |                 13.489 |
| 4     | Enero de 2017–febrero de 2018   | Marzo–abril de 2018       |                   53.351 |                 11.178 |

- **Modelos y métrica.** Usamos un clasificador de referencia (*dummy*) con la frecuencia de atraso del entrenamiento, acordamos la regresión logística como modelo principal y mantuvimos un bosque aleatorio de 100 árboles como comparación flexible. La búsqueda histórica consideró seis configuraciones de regresión logística y diez de bosque aleatorio. Utilizamos la precisión promedio (AP) para evaluar el ordenamiento por riesgo y definimos un cupo ilustrativo de hasta el 20 % de alertas en validación. Usamos el puntaje para ordenar pedidos y no lo certificamos como una probabilidad calibrada.
- **Mes de compra.** El paquete inicial representaba el mes con un número del 1 al 12. Para el avance, acordamos representarlo con doce categorías fijas del calendario, once indicadores y enero como referencia. La regresión logística y el bosque incorporaron esa representación en el notebook, con los hiperparámetros históricos. Recalculamos el corte de alertas con datos de validación y mantuvimos el cupo ilustrativo. En las rondas sin ejemplos de un mes, su efecto específico quedó sin estimar. La aplicación de esa etapa seguía asociada al modelo histórico con mes numérico.
- **Corrección temporal y prueba histórica.** Incorporamos un segundo corte para que las entregas usadas en la selección del modelo y del umbral ya fueran conocidas antes del 1 de mayo de 2018. Conservamos la evidencia de la ejecución anterior, que ya había utilizado el periodo de prueba de mayo–agosto de 2018, con 25.551 pedidos. La revisión del mes categórico repitió los ajustes en las cuatro rondas con parámetros fijos. La evaluamos en desarrollo y no volvimos a utilizar ese conjunto de prueba.

#### Qué presentamos

La presentación de avance cubrió el problema, el usuario, la integración, los controles de calidad, los descriptivos y la propuesta de validación y BI. Construimos los descriptivos sobre **68.010 pedidos de entrenamiento final**, con **4.944 atrasados (7,27 %)** y 63.066 sin atraso. Mostramos el balance de la etiqueta, la variación mensual por fecha de aprobación, la distribución y los rangos del plazo prometido, y las tasas por peso registrado y por estado de destino. El plazo prometido registró una mediana de 24 días y un máximo de 156 días. Para las tasas por peso usamos los pedidos con peso registrado y, para las de destino, mostramos tres tasas altas y tres bajas con sus tamaños de grupo.

Dejamos como respaldo las variables principales y el calendario detallado de las cuatro rondas. Presentamos la consulta de riesgo y el tablero como el producto propuesto para la etapa siguiente. Mantuvimos la distinción entre el puntaje individual del modelo y los conteos y tasas observadas en el análisis histórico.

### 2. Luego de la retroalimentación docente

La retroalimentación fue incorporar **datos de Chile** y pasar a **rondas mensuales**. Planteamos el reentrenamiento mes a mes para representar mejor el orden de llegada de la información y comparar el desempeño entre periodos.

#### Nuestro registro cronológico para la Entrega Final

Las entradas son una versión redactada en primera persona de nuestro registro diario (`entrega_final/BITACORA.md`), con las mismas fechas y cifras. Los apartados «Próximo» describen la situación al cierre de cada entrada. Las rutas de este registro son relativas a `entrega_final/`. La fecha aproximada de entrega consignada en la cabecera del registro era el 11 de diciembre de 2026.

##### 2026-11-27 (vie) · Día 0 — Punto de partida

**Lo que logramos en el avance (presentado el 08/10/2026, dataset Olist, Brasil):**

- Pregunta: ¿qué pedidos presentan mayor riesgo de entrega tardía con la información disponible al aprobarlos?
- ETL de 9 tablas CSV → base de 99.441 pedidos; 96.395 elegibles (61 excluidos por fechas inconsistentes).
- Particiones temporales: entrenamiento de 68.010 pedidos (ene-2017 a abr-2018); test histórico de 25.551 (may–ago 2018).
- 26 predictores (plazos, calendario, ítems, pagos, ubicación, categoría); objetivo binario de atraso (4.944 atrasados vs. 63.066 en entrenamiento).
- Modelos: Dummy, regresión logística y bosque aleatorio; validación en 4 rondas temporales; métrica AP; corte de alertas con cupo ilustrativo del 20 %.
- Propuesta BI: consulta de pedidos con puntaje/alerta + tablero histórico.

**Retroalimentación docente:**

1. Buscar una base de datos con datos de **Chile**.
2. Que el **entrenamiento sea mensual**.

**Hicimos hoy:**

- Revisamos el enunciado (`Trabajo BIML 2026-1.pdf`) y la rúbrica.
- Elaboramos el plan de implementación para la entrega final (`docs/plan_implementacion.md`).
- Creamos el repositorio nuevo `entrega_final/` (git) con estructura de carpetas, README con historial de versiones y esta bitácora.
- Redactamos el prompt para el agente de búsqueda de datos chilenos (`docs/prompt_busqueda_datos_chile.md`).

**Decisiones (y por qué):**

- Entendemos «mensual» como reentrenar cada mes (walk-forward) → responde a la retroalimentación y demuestra que el pipeline es mantenible en el tiempo (requisito del enunciado).
- Mantenemos la temática de atrasos y logística → reutilizamos el diseño metodológico del avance.
- Partimos con un repositorio desde cero → el código del avance no estaba disponible en este computador; Olist queda como referencia de diseño.

**Problemas / bloqueos:**

- Nos falta la fuente de datos chilena. Riesgo: que no exista dato público a nivel de registro con atraso observable → el prompt pide alternativas (agregados mensuales u objetivo proxy).

**Búsqueda de datos (también hecha hoy):** encontramos 7 fuentes candidatas; el detalle está en `docs/fuentes_candidatas.md`. Verificamos las URL clave (HTTP 200).

- Recomendada: **DTPM, Reporte de Desfases** (buses de Red, Santiago). Cada fila es un paso de un bus por un paradero, con hora programada y hora real. Hay datos mensuales de 2018 a oct-2026.
- Respaldo: **ChileCompra, Licitaciones** (fecha estimada vs. fecha real de adjudicación).
- Búsqueda 2 (e-commerce/courier: Mercado Libre, Correos de Chile, Chilexpress, SERNAC, etc.): **no hay datos públicos por pedido con fecha prometida y fecha real**. La API de Mercado Libre exige token de vendedor; Correos no está obligado a responder solicitudes de acceso (Ley 20.285, art. 10). La mejor opción del rubro sería pedir a SERNAC, vía Ley de Transparencia, los reclamos por retraso (datos agregados; plazo de 20–30 días hábiles).
- La decisión final queda pendiente entre nosotros.

**Próximo (Día 1):** revisar los candidatos del agente buscador, descargar muestras, elegir principal y respaldo.

**Responsables:** Luciano y Cristóbal

---

##### 2026-11-29 (dom) · Día 1

**Hicimos:**

- Buscamos datos de e-commerce y courier en Chile (Mercado Libre, Correos, Chilexpress, SERNAC, INE, Kaggle): no hay datos públicos por pedido. El detalle está en `docs/fuentes_candidatas.md`.
- Revisamos la API de Mercado Libre: solo entrega los envíos del vendedor autenticado, así que no sirve como dataset.
- Evaluamos `dataset_SCL.csv` (vuelos desde Santiago, 2017): lo aprobaríamos con condiciones (un solo año, licencia y fuga en las columnas "-O").
- Verificamos la cobertura de DTPM consultando cada archivo mensual (HTTP HEAD): 519 archivos de feb-2018 a oct-2026. U2, U3, U4 y U5 siguen vigentes; los huecos están en 2019–2020 y en oct-2025.
- Redactamos la propuesta detallada de DTPM: `docs/propuesta_dtpm.md` (fuente, columnas, fuga, objetivo, diseño mensual, ETL, BI, riesgos).

**Decisiones (y por qué):**

- Proponemos como principal DTPM U3, periodo 2022–2026. Es la única fuente chilena con hora comprometida y hora real por registro, con historia larga y actualizada cada mes.

**Problemas / bloqueos:**

- No está documentado el significado de algunas columnas (`desfase_efectivo`, `FEO`, `FT_ICR`, `hppp`, `q1`, `q2`) y la licencia no es explícita.

**Aclaración nuestra (29/11):** la pregunta del avance **no se modifica**: buscamos una base chilena de pedidos equivalente a Olist. Revisamos el encabezado real de las órdenes de compra de ChileCompra (79 columnas, ene-2025): no tienen fecha comprometida ni fecha real de entrega. Dejamos DTPM solo como alternativa si no hay otra salida, porque cambia la pregunta.

**Base SCL (vuelos desde Santiago, 2017):** decidimos considerarla. Origen: desafío técnico de LATAM Airlines ("public and real data"). Hay una copia en GitHub (`jsalazarsch/Delay_SCL`, 8,7 MB, sin licencia). Según el diccionario oficial, `DIA`/`MES`/`AÑO`/`DIANOM` corresponden a la **operación**, así que son fuga y los recalculamos desde `Fecha-I`. La propuesta completa está en `docs/propuesta_scl.md` (mantiene la pregunta: pedido → vuelo programado; walk-forward ene–mar / abr–sep / test oct–dic).

**Verificación de dataset_SCL.csv (descargado hoy, SHA-256 en `data/raw/MANIFEST.md`):**

- 68.206 vuelos, 18 columnas, 12.614 atrasos de más de 15 min (18,49 %): coincide con lo que teníamos. Todos salen de SCEL (Santiago).
- Confirmamos la fuga: `DIA`/`DIANOM`/`MES` siguen a `Fecha-O` en los 306 vuelos que cambian de día. Los recalculamos desde `Fecha-I`.
- El atraso va de −14 a 161 min, sin extremos: el archivo parece recortado (lo declararemos).
- La tasa de atraso mensual varía entre 11,5 % (mar) y 29,3 % (jul), lo que justifica el reentrenamiento mensual.
- El detalle está en `docs/propuesta_scl.md` §10.

**Observaciones adicionales sobre DTPM (incorporadas):** agregamos el §15 «Consideraciones para la implementación» a `docs/propuesta_dtpm.md`, sin cambiar la pregunta. Temas: clave de la pasada programada antes de quitar duplicados, variables del programa vigente, umbral fijado antes del test y clase «sin atraso», conteo mensual de pasadas sin etiqueta y cruces de medianoche, uso solo de reportes publicados antes del corte (el desfase de publicación va de unas 2 semanas a 2 meses; regla m−2), hueco de oct-2025, demo con un mes de desarrollo y alcance limitado a los paraderos de control de la U3.

**Verificación DTPM U3, sep-2026 (descargado hoy):**

- 84.883 filas, 31 columnas. 989 pasadas (1,2 %) quedan sin hora real.
- Clave única de la pasada programada: (`po_anexo5row_id`, `fecha`). No hay duplicados que eliminar.
- Confirmamos lo que se había observado: 7.251 pasos observados están asociados a dos horarios (19,8 % de las filas). Concentran el 52 % de los atrasos de más de 5 min y casi todos los extremos.
- Atraso de más de 5 min: 24,8 %. `desfase_efectivo` sugiere una tolerancia de unos 4 min.
- `fecha` corresponde al día de servicio. Hay 7 columnas constantes en este mes.
- El detalle está en `docs/propuesta_dtpm.md` §16.

**Comparación de 3 meses DTPM U3 (ene-2022, jun-2024 en csv, sep-2026):**

- Esquema idéntico y clave (`po_anexo5row_id`, `fecha`) sin duplicados en los tres. La clave alternativa falla en 2022.
- Atraso de más de 5 min estable: 24,7–24,8 %. La tolerancia de unos 4 min y la fórmula de `desfase_efectivo` son idénticas.
- Paso compartido: 17–22 % de las filas.
- El csv usa fechas dd-mm-aaaa: hay que parsearlas con formato explícito.
- **Hallazgo:** los servicios y paraderos controlados rotan. Solo 21 de los 88 paraderos de sep-2026 estaban en ene-2022. Esto implica categorías nuevas en el walk-forward y un alcance «servicios bajo control de cada mes».
- El detalle está en `docs/propuesta_dtpm.md` §17.

**Próximo:** descargar muestras de U3 (ene-2022, jun-2024 en csv, oct-2026) para confirmar las filas y la distribución del atraso.

**Responsables:** Luciano y Cristóbal

---

##### 2026-12-01 (mar) · Día 3

**Hicimos:**

- Elegimos la base **DTPM U3**.
- Desarrollamos `src/ingest.py`: descarga incremental, registro de huellas (`reports/manifest_dtpm.csv`), lectura de xlsx y csv con formatos explícitos, reparación de encabezados dañados y de fechas mixtas, y un parquet por mes.
- Descargamos los **94 meses publicados** de U3 (feb-2018 a oct-2026, 683 MB, 4,83 millones de pasadas). Hay 14 meses no publicados entre ene-2018 y dic-2026.
- Desarrollamos `src/profile_months.py` (perfil mensual y anual) y `src/paraderos.py` (presencia, renovación y persistencia de paraderos y servicios).
- Generamos `docs/diccionario_dtpm.html` con `src/build_diccionario.py`: atributos, roles, gráficos de cobertura, atraso y presencia, y hallazgos.

**Hallazgos:**

- Hay tres regímenes de control: 2018–mar-2020 (5–6 servicios), oct-2020–2021 (reinicio) y 2022+ (operación estable, 36–58 servicios).
- La tasa de atraso de más de 5 min sube de ~22–24 % (2022–2024) a 30 % (2025). Hay drift.
- Los paraderos rotan: un panel fijo de 94 paraderos cubre ~96 % de 2022–2024, pero solo ~27 % de ago–oct 2026.
- Resolvimos problemas de lectura: fechas mixtas en feb-2019, encabezado dañado en abr-2021 y may-2024, csv con fechas dd-mm-aaaa.

**Decisiones pendientes (nuestras):**

- Periodo del modelo (propuesta: desde ene-2022).
- Paraderos: todos los activos de cada mes (propuesta) o un panel fijo de 94.

**Próximo:** variables, walk-forward mensual (m−2, X = 5), monitoreo, CLI y Streamlit.

**Responsables:** Luciano y Cristóbal

**Actualización del mismo día (nuestra decisión):**

- Definimos el alcance **2022–2025**: entrenamiento mensual de ene-2022 a dic-2024; **2025 como test**, con el modelo congelado hasta dic-2024. Paraderos: panel fijo definido solo con el entrenamiento.
- Eliminamos los años fuera de alcance: 47 archivos crudos (262 MB) y 47 parquet (2018–2021 y 2026). El manifiesto conserva su URL y SHA-256. Los resúmenes del periodo completo están en `reports/archivo_2018_2026/`.
- Panel: 90 paraderos presentes en ≥ 75 % de los 36 meses de entrenamiento; cubre el 81,4 % de las pasadas de 2025 (61 % en dic-2025).
- Los datos que quedan no cambiaron: 47 meses (falta oct-2025), 2.967.850 pasadas; atraso > 5 min de 22,9 / 21,6 / 24,2 / 30,3 % (2022 a 2025).
- Cambios en el código: `ingest.py --eliminar-fuera-de-rango`, `paraderos.py` (panel y cobertura), `build_diccionario.py` (alcance 2022–2025), `config.yaml` y `tests/test_panel.py`. Regeneramos el diccionario HTML.
- El detalle está en `docs/propuesta_dtpm.md` §19.

---

##### 2026-12-02 (mié) · Día 4

**Decisiones nuestras:** base analítica y modelado, en 10 puntos (detalle en `docs/propuesta_dtpm.md` §20). Entre ellas:

- la etiqueta pasa a ser `desfase_efectivo > 0`, la tolerancia oficial;
- usamos cuatro modelos, con una red neuronal MLP como cuarto modelo comparado;
- reportamos dos reglas de alerta.

**Hicimos:**

- `src/features.py`: construimos la base analítica con 2.742.734 pasadas del panel.
  - Hay 15.840 sin etiqueta y 2.025 incoherentes (desfase 0 con atraso > 5 min); quedan 2.724.869 modelables.
  - La tasa de atraso por año es 28,1 / 27,0 / 30,8 / 36,9 %.
- Escribimos los tests de fuga, de historia (≤ *m* − 2) y del panel: pasan los 10 tests.
- `src/models.py`: Dummy, logística, HGB y MLP con embeddings, tarea auxiliar y *warm start*.
- Probamos la GPU (MPS): con esta red la CPU fue más rápida (3,0 s vs 5,2 s), así que usamos CPU.
- Dejamos listos `src/walkforward.py` (30 rondas) y `src/final_test.py` (test 2025 único). El prototipo está en `app/streamlit_app.py`.

**Responsables:** Luciano y Cristóbal

**Resultados (madrugada del 03/12):**

- Validación mensual con 30 rondas.
  - AP de los modelos reentrenados: Dummy 0,287 · logística 0,428 · **HGB 0,440** · MLP 0,429.
  - El reentrenamiento mensual supera al estático en los tres modelos.
  - El mejor en validación es HGB.
- Test 2025, evaluado una sola vez con el modelo congelado.
  - AP: Dummy 0,369 · logística 0,517 · **HGB 0,524** · MLP 0,479.
  - Regla B con HGB: marca el 27,7 % de las pasadas (en 2024 marcaba el 20 %), mientras el atraso real subió de 30,8 % a 36,9 %.
- Sensibilidades: contar las pasadas sin etiqueta como atrasadas no cambia los resultados; "un paso, una pasada" deja una tasa de 26,7 % y un AP de 0,443.
- Monitoreo: hay PSI > 0,25 en tasas históricas, carga programada y composición de servicios. La regla "revisar o reentrenar" se activa todos los meses.
- Corregimos el PSI: dejamos fuera `tasa_global` porque es constante dentro de cada mes.
- Dejamos listos, y probados sin errores, el informe (`docs/informe_final.md`), la guía (`docs/guia-interpretaciones.md`), la presentación (`presentacion/presentacion_final.html`) y el prototipo.

#### Precisiones del protocolo aplicado en DTPM

Realizamos las 30 rondas de validación mensual de julio de 2022 a diciembre de 2024. Para predecir el mes m usamos etiquetas e históricos de meses hasta m − 2 inclusive. Hicimos la comparación entre modelo fijo y reentrenado sobre esas mismas ventanas. En la evaluación principal de 2025 mantuvimos congelados los parámetros del modelo y actualizamos las variables históricas con el mismo rezago. El criterio principal de comparación fue la AP media en validación. Para el tablero definimos el cupo mensual del 20 % de mayor riesgo y el umbral fijo determinado con predicciones de validación de 2024.

En nuestro registro de esta etapa identificamos el manifiesto `reports/manifest_dtpm.csv`, la configuración `config.yaml`, la validación `src/walkforward.py` y la evaluación `src/final_test.py`, disponibles en `Entrega/entrega_final/`. Presentamos la comparación entre modelo fijo y reentrenado en el anexo E de `presentacion_Final .html`.

#### Por qué no usamos series de tiempo

Nuestra pregunta es a nivel de evento: dado un pedido (Olist) o una pasada programada de bus (DTPM), estimamos el riesgo de que se atrase con la información disponible antes de que ocurra. Por eso la unidad de análisis es cada pedido o cada pasada, con una etiqueta binaria, y no una serie agregada en el tiempo. Un modelo de series de tiempo pronosticaría cuántos atrasos habrá o cuál será la tasa de atraso de un periodo. Con ese enfoque no podríamos ordenar eventos individuales por riesgo, que es lo que necesita el usuario para priorizar el seguimiento.

El tiempo sí está presente en el diseño, pero como orden de la información y no como serie modelada. La validación avanza mes a mes y entrena solo con lo conocido hasta ese momento (walk-forward, con la regla m − 2 en DTPM). Incorporamos variables de calendario y tasas históricas calculadas con meses ya publicados, y monitoreamos el cambio de nivel del atraso entre periodos. Además, las series agregadas disponibles son cortas: 20 meses en Olist, con una tasa mensual de atraso que varía entre cerca de 1 % y 19 %, y 36 meses de entrenamiento en DTPM.

### 3. Experimentos posteriores y cierre

#### Fuentes de fecha y control de versiones

En esta sección distinguimos tres tipos de fecha:

- **Fecha de trabajo.** Es el día que consignamos en la bitácora o en el resumen del 3 de diciembre (`RESUMEN_GENERAL.md`, en la raíz del trabajo y con fecha de registro del 3 de diciembre a las 10:47).
- **Fecha de registro.** Es la fecha y hora de modificación de los archivos de respaldo. En los paquetes que enviamos a Modal y recibimos desde esa plataforma, corresponde a la fecha interna de los archivos comprimidos. Cuando un hito comprende varios archivos, informamos el intervalo entre el primero y el último.
- **Fecha de exposición.** Es el 3 de diciembre de 2026.

El repositorio `entrega_final/` tiene el control de versiones inicializado, pero al 3 de diciembre de 2026 no registra commits. Las carpetas `olist_mensual/` y `modal_calibracion/` no tienen repositorio. Por eso asociamos los hitos con su evidencia mediante las fechas de registro. El control de versiones queda en nuestra carpeta de trabajo original; la copia de entrega en `Entrega/` no lo incluye, pero conserva las fechas de modificación originales. Nuestros registros de ejecución (`wf_log.txt`, `log_corrida.txt` y los `.log` de las pruebas) consignan duraciones, pero no la hora.

**Precisión sobre la entrada del 2 de diciembre.** En esa entrada situamos los resultados de la validación mensual y del test de 2025 en la «madrugada del 03/12». Sin embargo, los archivos correspondientes tienen fecha de registro del 2 de diciembre, entre las 01:29 y las 01:39: `reports/wf/`, `reports/walkforward_resumen_U3.csv`, `reports/test2025_metricas_U3.csv` y `reports/monitoreo_2025_U3.csv`. Conservamos la entrada sin cambios y dejamos consignadas ambas fechas.

#### Cronología de la entrega final según los registros

Las rutas son relativas a `Entrega/`, salvo que se indique otra ubicación.


| Fecha de registro                      | Hito                                                                                                                                                                                        | Archivo de respaldo                                                                                                                                                                                                                                                       |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2 de diciembre de 2026 · 01:24–01:39 | Construimos la base analítica de DTPM y ejecutamos la validación mensual de 30 rondas, el modelo congelado, el test de 2025 y el monitoreo.                                               | `entrega_final/src/features.py`, `walkforward.py`, `final_test.py` y `monitor.py`; `entrega_final/reports/walkforward_resumen_U3.csv`, `test2025_metricas_U3.csv` y `monitoreo_2025_U3.csv`                                                                               |
| 2 de diciembre · 01:41–01:43         | Elaboramos el informe, la guía de interpretaciones y una primera presentación, construida solo con DTPM. Esta versión no es la que expusimos.                                            | `entrega_final/docs/informe_final.md`, `entrega_final/presentacion/construir.py` y `presentacion_final.html`                                                                                                                                                              |
| 3 de diciembre · 01:56–02:11         | Prueba A: actualización mensual durante 2025 con ventana creciente (A1) y ventana móvil de doce meses (A2). Hicimos la selección con la validación de 2024 y evaluamos una vez en 2025. | `entrega_final/Pruebas/A_reentrenamiento_2025/README.md`, `correr.py` y `resultados/seleccion_validacion_2024.json`, `metricas_totales.csv` y `log_corrida.txt`                                                                                                           |
| 3 de diciembre · 01:57–02:46         | Prueba B: variables B1, B2 y B3. Elegimos B2 por la AP media de HGB en la validación de 2022–2024.                                                                                        | `entrega_final/Pruebas/B_variables/README.md`, `variables.py`, `correr.py`, `test_fuga.py`, `datos/lluvia_quinta_normal_330020.csv` y `resultados/eleccion.json`, `validacion_por_mes.csv` y `test2025_B2_hgb.csv`                                                        |
| 3 de diciembre · 01:56–02:59         | Prueba C: tamaño de la muestra (C1), grilla de nueve configuraciones (C2), combinación de modelos (C3) y combinación de C1 y C2 (C4).                                                    | `entrega_final/Pruebas/C_modelo/README.md`, `correr.py` y `resultados/grilla_2024.csv`, `c3_combinaciones.csv`, `c4_resumen.json` y `logs/`                                                                                                                               |
| 3 de diciembre · 01:56–02:00         | Prueba D: calibración por desplazamiento del intercepto, Platt e isotónica. Elegimos el método por el menor Brier en la validación de 2023–2024.                                       | `entrega_final/Pruebas/D_calibracion/README.md`, `correr.py` y `resultados/eleccion.json`, `validacion_resumen.csv` y `test2025_resumen.csv`                                                                                                                              |
| 3 de diciembre · 03:00–03:19         | Consolidamos las pruebas A–D en un registro común.                                                                                                                                        | `entrega_final/Pruebas/comun.py`, `comparar.py` y `resultados_todas.csv`                                                                                                                                                                                                  |
| 3 de diciembre · 08:15                | Comparamos las pruebas A–D.                                                                                                                                                                | `entrega_final/Pruebas/README.md`, `comparacion.csv` y `comparacion_ap.png`                                                                                                                                                                                               |
| 3 de diciembre · 08:17–08:24         | Ejecución mensual de referencia de Olist: diez rondas, cuatro modelos con los hiperparámetros de partida de DTPM, test de mayo–agosto de 2018 y reporte.                                 | `olist_mensual/config.yaml`, `src/datos.py`, `modelos.py`, `mensual.py` y `reporte.py`, `tests/test_fuga.py`, `reports/metricas_test.csv`, `decisiones.json` y `resultados_olist_mensual.html`                                                                            |
| 3 de diciembre · 11:47–11:57         | Búsqueda de hiperparámetros de Olist en las diez rondas de validación y evaluación única del test con la configuración elegida. Estas son las cifras de Olist que presentamos.        | `olist_mensual/ajuste_hiperparametros/README.md`, `modelos_param.py`, `correr.py` y `resultados/grilla_validacion.csv`, `elegidos.json`, `metricas_test.csv` y `comparacion.csv`                                                                                          |
| 3 de diciembre · 12:38–12:40         | Comparación de la red de Olist con una y dos salidas (anexo D).                                                                                                                            | `olist_mensual/salida_auxiliar/README.md`, `correr.py` y `resultados/resumen.csv` y `diferencias_bootstrap.csv`                                                                                                                                                           |
| 3 de diciembre · 12:57                | Cifras del diagnóstico de la AP en el test de Olist (lámina «¿Por qué el AP es bajo?»).                                                                                               | `olist_mensual/presentacion/diagnostico.py` y `diagnostico.json`                                                                                                                                                                                                          |
| 3 de diciembre · 13:45–13:57         | Preparamos la búsqueda aleatoria en Modal: 136 pruebas fijas, 68 por base, con datos solo de validación.                                                                                  | `modal_calibracion/README.md`, `espacio.py`, `calibrar_modal.py`, `nucleo/prueba.py`, `pruebas.json` y `empaquetar.py`; paquete `modal_calibracion.zip` en la raíz del trabajo                                                                                           |
| 3 de diciembre · 14:04–14:22         | Ejecutamos la búsqueda en Modal y recibimos los resultados: pruebas rápidas a las 14:04 y pruebas completas entre las 14:10 y las 14:21. En la copia, los JSON de `resultados/` tienen la fecha de registro de su extracción (14:24).                                                  | `resultados_calibracion.zip` en la raíz del trabajo; `modal_calibracion/resultados/*.json`                                                                                                                                                                               |
| 3 de diciembre · 14:24–14:35         | Elegimos la configuración por base y modelo, y evaluamos el test una sola vez en el computador local. Preparamos `elegir.py` y `evaluar_test_local.py` a las 13:49–13:50 y los ejecutamos en este intervalo.                                                                                      | `modal_calibracion/elegir.py`, `resultados/elegidos.json` y `resumen.csv`, `evaluar_test_local.py` y `test_local/metricas_test.csv` y `resumen_test.csv`                                                                                                                  |
| 3 de diciembre · 14:37–14:54         | Preparamos la presentación y la demostración: documento explicativo, prototipo de Streamlit con ambas bases, capturas del tablero y construcción de la presentación.                    | `olist_mensual/presentacion/explicativo.py` (14:37), `entrega_final/app/streamlit_app.py` (14:51), `olist_mensual/presentacion/capturas_dashboard/` (14:52), `olist_mensual/presentacion/construir.py` (14:54) y `presentacion_Final .html` (14:54) |
| 3 de diciembre · fecha de exposición | Expusimos la presentación final y demostramos el prototipo.                                                                                                                                | `presentacion_Final .html` y `entrega_final/app/streamlit_app.py`                                                                                                                                                                                                         |

#### Pruebas de mejora con DTPM · documentadas al 3 de diciembre

Registramos cuatro líneas de trabajo adicionales a la evaluación con el modelo congelado.


| Prueba                      | Variante evaluada                                                                                                                                                                                                                       | Fecha de registro              | Respaldo                                        |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- | ------------------------------------------------- |
| A · Actualización mensual | Ventana creciente y ventana móvil de doce meses, con datos disponibles al corte de cada mes.                                                                                                                                           | 3 de diciembre · 01:56–02:11 | `entrega_final/Pruebas/A_reentrenamiento_2025/` |
| B · Variables              | Historial más desagregado, intervalos entre pasadas programadas y variables de calendario. Tratamos la variante con lluvia observada como un escenario exploratorio, porque ese dato aún no estaba disponible al momento de predecir. | 3 de diciembre · 01:57–02:46 | `entrega_final/Pruebas/B_variables/`            |
| C · Ajuste de modelos      | Cambios en la cantidad de datos, búsqueda acotada de parámetros y combinación de modelos.                                                                                                                                            | 3 de diciembre · 01:56–02:59 | `entrega_final/Pruebas/C_modelo/`               |
| D · Calibración           | Comparación del desplazamiento del intercepto, la calibración logística (Platt) y la calibración isotónica.                                                                                                                        | 3 de diciembre · 01:56–02:00 | `entrega_final/Pruebas/D_calibracion/`          |

En estas pruebas usamos la validación para decidir las configuraciones dentro de cada línea. La ventana móvil de doce meses con HistGradientBoosting (HGB) registró una AP de 0,5474 en el periodo de prueba de 2025, frente a 0,5236 del modelo congelado en el registro técnico. En la presentación mantuvimos el resultado congelado como referencia principal y no incluimos las pruebas A–D. Estas pruebas fueron retrospectivas, porque el periodo de 2025 ya lo habíamos consultado.

Nuestro resumen identifica como respaldo `entrega_final/Pruebas/resultados_todas.csv` y los registros de cada variante en `entrega_final/Pruebas/`. En `Entrega/` incluimos el código, los README, los CSV, los JSON, las figuras y los registros de las cuatro pruebas. Excluimos los modelos `.pt` y las predicciones `.parquet`, que el código de cada prueba vuelve a generar.

#### Retorno a Olist y cierre de la entrega

Retomamos la pregunta del avance con Olist para contrastar el flujo mensual con el caso chileno. En DTPM habíamos documentado cambios en la cobertura de los puntos de control y en la frecuencia de atrasos, además de un conjunto acotado de atributos operacionales disponibles antes del viaje. Planteamos el contraste con dos poblaciones y dos definiciones de atraso distintas.

En Olist conservamos los **26 predictores originales del avance** y comparamos los mismos cuatro tipos de modelos que en el caso DTPM. Realizamos **diez rondas mensuales, de julio de 2017 a abril de 2018**. En cada ronda entrenamos con pedidos aprobados y ya entregados antes de su inicio. Hicimos la evaluación de mayo a agosto de 2018 con la configuración congelada al comenzar mayo. Aplicamos el cupo mensual del 20 % y un umbral fijo determinado en la validación de enero a abril de 2018.

Desarrollamos el cierre en cuatro corridas registradas el 3 de diciembre:

1. **Ejecución mensual de referencia, de 08:17 a 08:24.** Usó los hiperparámetros de partida del proyecto DTPM. La regresión logística registró una AP de 0,0907 en el test. Respaldo: `olist_mensual/reports/metricas_test.csv` y `olist_mensual/reports/resultados_olist_mensual.html`.
2. **Búsqueda de hiperparámetros en validación, de 11:47 a 11:57.** Probamos 6 configuraciones de la regresión logística, 60 de HGB y 4 de la red. El criterio fue la mayor AP mensual promedio y, ante diferencias menores que 0,002, la configuración más simple. Elegimos C = 0,01 para la regresión logística; 3 hojas, 100 iteraciones, tasa 0,05, mínimo de 1.000 pedidos por hoja y L2 = 30 para HGB; y capas 64 → 32, *dropout* 0,3 y *weight decay* 0,0001 para la red. La regresión logística registró una AP de 0,0882 en el test, que presentamos como 0,088 en el cuerpo de la presentación. Respaldo: `olist_mensual/ajuste_hiperparametros/resultados/elegidos.json` y `metricas_test.csv`.
3. **Comprobación de la salida auxiliar de la red, de 12:38 a 12:40, y diagnóstico con el plazo prometido, a las 12:57.** Respaldo: `olist_mensual/salida_auxiliar/resultados/` y `olist_mensual/presentacion/diagnostico.json`.
4. **Búsqueda aleatoria ampliada en Modal, de 13:45 a 14:35.** La registramos como un experimento separado, común a Olist y DTPM. La configuración elegida para la regresión logística de Olist registró una AP de 0,0894 en el test, que el anexo C presentó como 0,089. Respaldo: `modal_calibracion/resultados/elegidos.json` y `modal_calibracion/test_local/metricas_test.csv`.

Cada cifra corresponde a su propia corrida sobre el periodo histórico de mayo a agosto de 2018, que ya habíamos utilizado en el avance.

En la presentación final dejamos **Olist como caso principal y DTPM como aplicación chilena**. Mostramos ambos casos en un prototipo común de Streamlit, con tablero mensual, ranking de riesgo y monitoreo del modelo.

#### Preparación de la presentación y la demostración final

Generamos la presentación expuesta con `olist_mensual/presentacion/construir.py` a partir de la plantilla visual del avance, `presentacion_html/presentacion_avance.html`. El script escribe `presentacion_olist.html`, que entregamos con el nombre `presentacion_Final .html`. Según su documentación, el script lee todas las cifras de los CSV y JSON del proyecto. Estas son las fuentes de cada lámina:


| Láminas                                        | Fuente de las cifras                                                                                                                    |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Datos, tasa de atraso mensual y rondas de Olist | `olist_mensual/reports/cuadre_filtros.csv`, `resumen_mensual.csv`, `rondas.csv` y `resumen_validacion.csv`                              |
| Validación, test y anexos A y B de Olist       | `olist_mensual/ajuste_hiperparametros/resultados/`                                                                                      |
| Diagnóstico de la AP en Olist                  | `olist_mensual/presentacion/diagnostico.json`                                                                                           |
| DTPM: pregunta, test de 2025 y anexo E          | `entrega_final/reports/test2025_metricas_U3.csv`, `walkforward_resumen_U3.csv`, `base_resumen_mensual_U3.csv` y `monitoreo_2025_U3.csv` |
| Anexo C · búsqueda en Modal                   | `modal_calibracion/resultados/elegidos.json` y `resumen.csv`, y `modal_calibracion/test_local/metricas_test.csv`                        |
| Anexo D · salida auxiliar                      | `olist_mensual/salida_auxiliar/resultados/resumen.csv` y `diferencias_bootstrap.csv`                                                    |
| Demostración                                   | Capturas de `olist_mensual/presentacion/capturas_dashboard/`, tomadas del prototipo `entrega_final/app/streamlit_app.py`                |

Actualizamos el prototipo el 3 de diciembre a las 14:51 para que leyera las dos bases. Para DTPM usa los resultados de `entrega_final/` y para Olist los de `olist_mensual/ajuste_hiperparametros/`. Las capturas del tablero quedaron registradas a las 14:52 y la presentación a las 14:54. Realizamos la exposición con demostración el 3 de diciembre de 2026.

## Resultados incluidos en la presentación final


| Caso y periodo de prueba      | Modelo presentado              | Tasa observada de atraso | Precisión promedio (AP) | Precisión de las alertas con cupo del 20 % |
| ------------------------------- | -------------------------------- | -------------------------: | -------------------------: | --------------------------------------------: |
| Olist · mayo–agosto de 2018 | Regresión logística          |                    4,4 % |                    0,088 |                                       8,2 % |
| DTPM U3 · 2025               | HistGradientBoosting congelado |                   36,9 % |                    0,524 |                                      56,3 % |

Los valores corresponden al cuerpo de la presentación final. Registramos las búsquedas y los análisis de sensibilidad en sus respectivos experimentos. El periodo de prueba de Olist ya lo habíamos utilizado en el avance y el de DTPM lo conocíamos antes de las pruebas de mejora. Por eso, las comparaciones entre versiones sobre esos periodos tienen alcance retrospectivo.

### Precisiones sobre la presentación expuesta

Registramos las siguientes precisiones sobre `presentacion_Final .html`, que mantenemos tal como la expusimos:

- **Lámina 2.** Los 96.395 pedidos elegibles incluyen 267 pedidos de 2016 (`olist_mensual/reports/resumen_mensual.csv`); el periodo indicado en la lámina comienza en enero de 2017.
- **Lámina 5.** Integramos 9 tablas; la lámina enumera 7 de ellas.
- **Lámina 11.** Con solo el plazo prometido como predictor, la AP en el test es 0,099 y el AUC 0,670, frente a 0,088 y 0,701 de la regresión logística presentada (`olist_mensual/presentacion/diagnostico.json`).
- **Lámina 17.** Los 11 meses de 2025 corresponden a los publicados; el DTPM no publicó el reporte de octubre de 2025.
- **Anexo C.** Las configuraciones de la búsqueda en Modal son distintas de las elegidas en la búsqueda de validación que se muestra en el cuerpo.
- **Anexo D.** La red usa los hiperparámetros de partida, no los elegidos en el anexo A.
- **Diferencias de reproducción.** Con la configuración inicial, la búsqueda en Modal registró para la red de DTPM una AP de 0,4778 en el test, frente a 0,4786 del modelo congelado (`entrega_final/reports/test2025_metricas_U3.csv`), y para el HGB de Olist una AP media de validación de 0,1069, frente a 0,1073 de la ejecución de referencia (`olist_mensual/reports/resumen_validacion.csv`).

### Cifras por corrida

Cada fila corresponde a una corrida distinta. Informamos las cifras con cuatro decimales, tal como figuran en el archivo de respaldo. La última fila de cada tabla reproduce lo que mostramos en la presentación, redondeado a tres decimales.

**Olist · AP en el test de mayo–agosto de 2018** (25.551 pedidos, tasa de atraso de 4,4 %)


| Corrida                                                               | Fecha de registro       |                    Regresión logística |                                      HGB |                                  Red MLP | Archivo de respaldo                                                 |
| ----------------------------------------------------------------------- | ------------------------- | -----------------------------------------: | -----------------------------------------: | -----------------------------------------: | --------------------------------------------------------------------- |
| Ejecución mensual de referencia, con los hiperparámetros de partida | 3 de diciembre · 08:20 |                                   0,0907 |                                   0,0833 |                                   0,0844 | `olist_mensual/reports/metricas_test.csv`                           |
| Configuración elegida en la búsqueda de validación                 | 3 de diciembre · 11:57 |                                   0,0882 |                                   0,0686 |                                   0,0800 | `olist_mensual/ajuste_hiperparametros/resultados/metricas_test.csv` |
| Modal · configuración inicial, evaluada de nuevo                    | 3 de diciembre · 14:35 |                                   0,0907 |                                   0,0833 |                                   0,0844 | `modal_calibracion/test_local/metricas_test.csv`                    |
| Modal · configuración elegida                                       | 3 de diciembre · 14:35 |                                   0,0894 |                                   0,0752 |                                   0,0836 | `modal_calibracion/test_local/metricas_test.csv`                    |
| **Presentación final**                                               | 3 de diciembre · 14:54 | Cuerpo: 0,088 · Anexo C: 0,091 → 0,089 | Cuerpo: 0,069 · Anexo C: 0,083 → 0,075 | Cuerpo: 0,080 · Anexo C: 0,084 → 0,084 | `presentacion_Final .html`                                          |

**DTPM U3 · AP en el test de 2025** (632.316 pasadas, tasa de atraso de 36,9 %)


| Corrida                                                                                                        | Fecha de registro              |   Regresión logística |                                      HGB |                 Red MLP | Archivo de respaldo                              |
| ---------------------------------------------------------------------------------------------------------------- | -------------------------------- | ------------------------: | -----------------------------------------: | ------------------------: | -------------------------------------------------- |
| Modelo congelado                                                                                               | 2 de diciembre · 01:38        |                  0,5167 |                                   0,5236 |                  0,4786 | `entrega_final/reports/test2025_metricas_U3.csv` |
| Prueba A1 · ventana creciente                                                                                 | 3 de diciembre · 02:10        |                  0,5203 |                                   0,5361 |                  0,5028 | `entrega_final/Pruebas/resultados_todas.csv`     |
| Prueba A2 · ventana móvil de doce meses                                                                      | 3 de diciembre · 02:10        |                      — |                                   0,5474 |                      — | `entrega_final/Pruebas/resultados_todas.csv`     |
| Prueba B2 · variables nuevas                                                                                  | 3 de diciembre · 02:40–02:45 |                  0,5233 |                                   0,5365 |                  0,4856 | `entrega_final/Pruebas/resultados_todas.csv`     |
| Prueba C4 · sin muestreo y `min_samples_leaf=500`                                                             | 3 de diciembre · 02:57        |                      — |                                   0,5265 |                      — | `entrega_final/Pruebas/resultados_todas.csv`     |
| Prueba D · método elegido en validación (Platt para la regresión logística; isotónica para HGB y la red) | 3 de diciembre · 01:59        |                  0,5174 |                                   0,5187 |                  0,4739 | `entrega_final/Pruebas/resultados_todas.csv`     |
| Modal · configuración inicial, evaluada de nuevo                                                             | 3 de diciembre · 14:35        |                  0,5167 |                                   0,5236 |                  0,4778 | `modal_calibracion/test_local/metricas_test.csv` |
| Modal · configuración elegida                                                                                | 3 de diciembre · 14:35        |                  0,5178 |                                   0,5261 |                  0,5136 | `modal_calibracion/test_local/metricas_test.csv` |
| **Presentación final**                                                                                        | 3 de diciembre · 14:54        | Anexo C: 0,517 → 0,518 | Cuerpo: 0,524 · Anexo C: 0,524 → 0,526 | Anexo C: 0,478 → 0,514 | `presentacion_Final .html`                       |

## Evidencia de cumplimiento de los objetivos


| Objetivo                                        | Evidencia del trabajo                                                                                                                                                                                                                                                                      |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Formular una necesidad y una solución concreta | Priorizamos pedidos para los equipos de operaciones y atención al cliente de Olist, y propusimos el seguimiento de servicios, horarios y puntos de control para la operación de la U3.                                                                                                   |
| Desarrollar un flujo multietapa                 | Realizamos la extracción, transformación y carga (ETL), la exploración de los datos, la construcción de etiquetas, los controles de disponibilidad temporal, el entrenamiento y la evaluación por periodos.                                                                           |
| Demostrar un flujo mantenible                   | Implementamos la ingesta y la trazabilidad por archivo, la validación cronológica y la comparación de un modelo fijo frente al reentrenamiento mensual. La arquitectura que presentamos conecta la incorporación de un periodo nuevo con la actualización de las salidas del tablero. |
| Entregar un prototipo y documentar su uso       | En la presentación final incluimos la arquitectura y capturas del tablero de Streamlit, con vistas de seguimiento mensual, ranking de riesgo y salud del modelo para las dos bases.                                                                                                       |
| Describir usuarios y riesgos de los datos       | Registramos riesgos de fuga de información, cambios entre periodos, cobertura parcial de los paraderos y uso de un umbral fijo. En DTPM dejamos las patentes fuera de los predictores y del tablero.                                                                                      |

## Contenido de `Entrega/` y ejecución

En la carpeta `Entrega/` reunimos los códigos, las configuraciones, los datos y los resultados que produjeron las cifras de la presentación final. Los originales permanecen en nuestras carpetas de trabajo. Mantuvimos los nombres de las carpetas porque los scripts se refieren entre sí con rutas relativas.

**Versión comprimida.** Para el envío dividimos `entrega_final/` en `entrega_final_1.zip` y `entrega_final_2.zip`, y `archive/` en `archive_1.zip` y `archive_2.zip`, cada uno de menos de 25 MB. Al descomprimir cada par se recupera la carpeta con su estructura original. Por tamaño, los zip de `entrega_final/` no incluyen:

- los 47 archivos originales del DTPM en `data/raw/dtpm/` (402 MB), que `python3 -m src.ingest` vuelve a descargar y que se pueden contrastar con la huella SHA-256 registrada en `reports/manifest_dtpm.csv`;
- los parquet intermedios de `data/processed/` (un archivo por mes, `base_analitica_U3.parquet` y `wf/`), que regeneran `src.paraderos`, `src.features` y `src.walkforward`.

Sí incluyen los resultados (CSV, JSON y figuras), los modelos de `models/` y `data/processed/test2025_pred.parquet`, que usa el prototipo de Streamlit. Con ellos se pueden revisar todas las cifras y abrir el tablero; para ejecutar de nuevo el flujo completo de DTPM hay que descargar los datos con los comandos indicados más abajo.


| Carpeta o archivo          | Contenido                                                                                                                                                                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `presentacion_Final .html` | Presentación que expusimos el 3 de diciembre de 2026.                                                                                                                                                                     |
| `entrega_final/`           | Flujo de DTPM: ingesta, panel, variables, modelos, validación mensual, test de 2025, monitoreo, tests, prototipo de Streamlit, informe, diccionario, datos (`data/`) y modelos (`models/`).                               |
| `entrega_final/Pruebas/`   | Pruebas A–D, con código, README, CSV, JSON, figuras y registros. Sin modelos `.pt` ni predicciones `.parquet`.                                                                                                           |
| `olist_mensual/`           | Flujo mensual de Olist, búsqueda de hiperparámetros (`ajuste_hiperparametros/`), salida auxiliar (`salida_auxiliar/`), diagnóstico y construcción de la presentación (`presentacion/`), y datos procesados (`data/`). |
| `modal_calibracion/`       | Búsqueda aleatoria en Modal: espacio de búsqueda, aplicación de Modal, núcleo de evaluación, datos de validación, resultados, elección y test local.                                                                |
| `presentacion_html/`       | Plantilla visual del avance, usada por `construir.py`.                                                                                                                                                                     |
| `avance/`                  | Respaldo del avance de octubre: planes, notebook, presentaciones del 7 y del 8 de octubre, guion, reportes, pautas y `LEEME_traspaso.md`. |
| `archive/`                 | Archivos CSV originales de Olist, que `olist_mensual/config.yaml` lee como `../archive`.                                                                                                                                   |

Orden de ejecución (requiere Python 3 y las dependencias de `entrega_final/requirements.txt`; la búsqueda en Modal requiere además una cuenta de Modal):

```bash
# DTPM (desde Entrega/entrega_final)
python3 -m src.ingest --unidad U3 --desde 2022-01 --hasta 2025-12
python3 -m src.paraderos --unidad U3
python3 -m src.features
python3 -m pytest tests
python3 -m src.walkforward
python3 -m src.final_test
python3 -m src.monitor
python3 -m Pruebas.comparar
streamlit run app/streamlit_app.py

# Olist (desde Entrega/olist_mensual)
python3 -m src.datos && python3 -m pytest tests && python3 -m src.mensual && python3 -m src.reporte
python3 -m ajuste_hiperparametros.correr --fase validacion
python3 -m ajuste_hiperparametros.correr --fase extension
python3 -m ajuste_hiperparametros.correr --fase test
python3 -m salida_auxiliar.correr
python3 -m presentacion.diagnostico
python3 -m presentacion.construir

# Búsqueda en Modal (desde Entrega/modal_calibracion)
modal run calibrar_modal.py --rapido
modal run --detach calibrar_modal.py
python3 elegir.py
python3 evaluar_test_local.py --elegidos resultados/elegidos.json
```

Los scripts de evaluación del test (`src/final_test.py`, `ajuste_hiperparametros/correr.py`, `salida_auxiliar/correr.py` y `evaluar_test_local.py`) no se ejecutan de nuevo si sus resultados ya existen, salvo que se indique `--forzar`. Las pruebas A–D, en cambio, vuelven a evaluar el test de 2025 si se ejecutan de nuevo, porque no incluimos sus predicciones, y `python3 -m Pruebas.comparar` reescribe `Pruebas/README.md`.

## Referencias

- Fuente del caso de comercio electrónico. [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- Fuente del caso chileno. [DTPM, indicadores de calidad de servicio y Reportes de Desfases de la U3](https://www.dtpm.cl/index.php/indicadores-de-operacion/indicadores-calidad-de-servicio-un3)
- Pauta de la presentación de avance, `Instrucciones_Presentacion_Avance.pdf`.
- Documentación del avance, `avance/Avance_Trabajo_1_Olist.html`, `avance/Avance_ML_Silva_Valenzuela.html` y `avance/notebooks/Trabajo_1_Olist.ipynb`. La presentación documenta el planteamiento, los descriptivos y la metodología de la primera entrega. El notebook conserva la revisión del avance y la ejecución histórica.
- Presentación final del proyecto, `Entrega/presentacion_Final .html`, generada por `olist_mensual/presentacion/construir.py`. Las láminas sobre validación, prueba y arquitectura documentan el protocolo y el producto. Los anexos A–E registran las configuraciones, el desempeño mensual, las búsquedas de hiperparámetros, la comparación de la salida auxiliar y el contraste temporal en DTPM.
- Nuestro resumen al 3 de diciembre de 2026, `RESUMEN_GENERAL.md`.
- Nuestro registro diario de la entrega final, `Entrega/entrega_final/BITACORA.md`.
