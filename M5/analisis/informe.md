# Informe: extracción terminológica en un texto jurídico con Qwen (CCAD-UNC)

## 1. Pregunta y alcance

¿Conviene reemplazar el procedimiento actual de extracción terminológica manual por Qwen, un modelo abierto alojado en el servicio de chat de CCAD-UNC, para extraer los términos de un texto jurídico, según su coincidencia con una lista de referencia elaborada manualmente?

La prueba evalúa solo la extracción monolingüe de términos. Quedan fuera los equivalentes, las definiciones y fichas, otros modelos, otros géneros textuales o lenguas, y la integración con herramientas de traducción asistida.

## 2. Procedimiento

- **Texto:** un poder especial (*special power of attorney*), anonimizado (los nombres, números y fechas están reemplazados por marcadores del tipo `[COUNTRY_1]`). Las salidas del modelo y la lista de referencia están en inglés.
- **Referencia (gold standard):** lista elaborada manualmente con criterios escritos. Tiene 101 filas y 100 términos únicos tras la normalización (*national electoral chamber* figura dos veces). De ellos, 75 son unidades nominales y 25 son unidades verbales o fraseológicas (por ejemplo *initiate and pursue*, *apply for (a certificate)*, *party to*).
- **Modelo y prompts:** Qwen en el chat de CCAD-UNC, con dos prompts (texto completo en `prompts.md`):
  - *Simple:* una sola instrucción ("Extraé los términos de este texto jurídico").
  - *Elaborado:* con definición de término, criterios de inclusión y exclusión y formato de salida en lista.
- **Ejecución:** 3 pruebas por prompt, cada una en un chat nuevo. Cada salida cubre el texto completo.
- **Normalización y comparación:** se normalizó cada lista (minúsculas, espacios y signos finales, marcadores unificados, errores tipográficos del original unificados, singular/plural y guiones) y se comparó con el gold. Cada candidato se clasificó como acierto estricto (coincidencia exacta o variante de forma) o se etiquetó con un tipo de error. El detalle de cada candidato está en la hoja `candidatos` de `comparacion.xlsx`.
- **Salidas del prompt simple:** no son listas. Para poder compararlas se tomaron como candidatos los fragmentos en inglés presentados como término (hoja `notas`). Las demás filas (marcadores, estructura, glosas en español) no entran en el cálculo.

## 3. Resultados

### 3.1 Precisión

| Prueba | Candidatos únicos | Aciertos | Precisión |
|---|---|---|---|
| Simple-1 | 24 | 19 | 79,2 % |
| Simple-2 | 26 | 13 | 50,0 % |
| Simple-3 | 2 | 2 | 100 % |
| Elaborado-1 | 105 | 51 | 48,6 % |
| Elaborado-2 | 83 | 47 | 56,6 % |
| Elaborado-3 | 76 | 47 | 61,8 % |
| **Promedio elaborado** | 88 | 48,3 | 55,7 % |

La precisión del prompt simple no es comparable con la del elaborado. Se calcula sobre muy pocos candidatos (24, 26 y 2) porque el modelo no devolvió una lista de términos. Interpretó "términos" como datos y campos del documento y entregó tablas de resumen con glosas en español, con una estructura distinta en cada repetición.

### 3.2 Cobertura del gold (prompt elaborado)

De los 100 términos del gold:

| Situación | Términos |
|---|---|
| Recuperados en las 3 repeticiones | 36 |
| Recuperados en 2 de 3 | 12 |
| Recuperados en 1 de 3 | 13 |
| Presentes solo con otros límites (otro recorte del mismo término) | 11 |
| No extraídos: unidades verbales o fraseológicas | 25 |
| Omisión de un término nominal | 3 |

En total, 61 términos del gold aparecen de forma exacta en al menos una de las 3 repeticiones, pero solo 36 en todas.

### 3.3 Coincidencia entre repeticiones

| Comparación | Jaccard |
|---|---|
| Simple 1 vs 2 | 0,064 |
| Simple 1 vs 3 | 0,000 |
| Simple 2 vs 3 | 0,037 |
| Elaborado 1 vs 2 | 0,516 |
| Elaborado 1 vs 3 | 0,602 |
| Elaborado 2 vs 3 | 0,639 |

El índice de Jaccard es la proporción de candidatos en común sobre el total de candidatos distintos entre dos pruebas (0 = nada en común, 1 = listas idénticas). Con el prompt elaborado, el modelo repite entre la mitad y dos tercios de sus candidatos. De los 127 candidatos distintos que produjo en total, 57 aparecen en las 3 pruebas, 23 en 2 y 47 en una sola. Con el prompt simple, 44 de 48 candidatos distintos aparecen en una sola prueba.

### 3.4 Tiempo

| Procedimiento | Tiempo para el texto (unas 2000 palabras) | Tiempo por 1000 palabras |
|---|---|---|
| Extracción manual (incluye la confección del gold) | 60 min | 30 min |
| Qwen, una pasada | 5 min | 2,5 min |

La pasada con el modelo es unas 12 veces más rápida que la extracción manual. Dos aclaraciones sobre la comparación:
- La cifra del modelo no incluye la revisión. No cuenta el tiempo de corregir los límites, descartar el ruido y completar los términos que faltan.
- La cifra manual incluye armar el gold. La extracción manual y la confección del gold standard fueron un solo trabajo de 60 minutos.

## 4. Análisis de errores

Conteo por tipo de error (hoja `errores`):

| Tipo | S-1 | S-2 | S-3 | E-1 | E-2 | E-3 |
|---|---|---|---|---|---|---|
| T1 Ruido léxico general | 0 | 0 | 0 | 11 | 1 | 1 |
| T2 Límite truncado | 0 | 1 | 0 | 2 | 4 | 0 |
| T3 Límite extendido | 1 | 2 | 0 | 5 | 5 | 5 |
| T4 Coordinación o fusión de términos | 0 | 1 | 0 | 9 | 0 | 2 |
| T5 Unidad poliléxica fragmentada | 1 | 0 | 0 | 2 | 2 | 2 |
| T6 Encabezado o enunciado (no es término) | 0 | 0 | 0 | 1 | 1 | 1 |
| T7 Forma alterada por el modelo | 2 | 0 | 0 | 0 | 0 | 0 |
| T8 Candidato válido ausente del gold | 0 | 7 | 0 | 21 | 19 | 15 |
| T9 Campo o valor no terminológico | 1 | 0 | 0 | 0 | 0 | 0 |
| T10 Núcleo nominal de una colocación verbal del gold | 0 | 1 | 0 | 2 | 3 | 2 |

*(S = prompt simple, E = prompt elaborado. En cada prueba, los aciertos y los casos de VAR completan el total de candidatos; ver la hoja `errores`.)*

### 4.1 Candidatos válidos que el gold no tiene (T8)

Es el grupo más grande de candidatos que no coinciden con el gold: entre 15 y 21 por prueba elaborada. Muchos se repiten en las 3 pruebas (*attorneys-in-fact*, *legal remedies*, *special domiciles*, *return receipt*, *legalization*, *case files*, *criminal and police record certificates*, *evidence of identity*). Son términos jurídicos del texto que la lista de referencia no incluye, por lo que habría que decidir caso por caso si el gold debe ampliarse.

- *Attorneys-in-fact* (el apoderado) es la figura central del poder. El gold tiene *attorney-at-law* (el abogado), un concepto distinto.
- Si todos los T8 fueran aceptados, la precisión del prompt elaborado subiría a 69,5 %, 80,7 % y 82,9 % en las pruebas 1, 2 y 3. Esa etiqueta es provisoria y está pendiente de revisión.

### 4.2 Límites incorrectos (T2, T3, T5)

- **Extendidos (T3):** 5 por prueba, casi los mismos en las tres. El modelo incluye modificadores o verbos del contexto: *registered telegrams* (gold: *telegrams*), *formal interrogatories*, *appeals for supervisory review*, *authenticated by apostille*, *duly registered public translator*.
- **Truncados (T2):** *ascendants* (gold: *ascendants of any degree*), *ministry of foreign affairs* (sin *international trade and worship*), *acknowledgment* y el título de la Convención de La Haya sin la fecha.
- **Fragmentación (T5):** las tres pruebas separan *civil registry* de *office of vital statistics*. El gold registra una unidad (*civil registry and office of vital statistics*).

Como estos errores se repiten con casi los mismos candidatos, son sistemáticos y no aleatorios.

### 4.3 Coordinación o fusión (T4)

*Demands and citations*, *interest and surcharges* y *birth, marriage and death certificates and records* aparecen como un solo ítem, mientras que el gold los registra por separado. Aparecen sobre todo en la primera repetición (9 casos, contra 0 y 2 en las otras dos).

### 4.4 Ruido léxico (T1)

La primera prueba elaborada tiene 11 candidatos de léxico general (*domiciled*, *restriction*, *proceeding*, *application*, *reports*, *searches*, *signature*…) y las otras dos tienen 1. El mismo prompt produjo una lista mucho más permisiva en una repetición.

### 4.5 Colocaciones verbales y fraseología (T10 y gold)

- Para *withdraw (claims)*, *raise (statutes of limitation)* o *seek reimbursement*, el modelo devuelve el núcleo nominal (*claims*, *statutes of limitation*, *reimbursement*). Es un término válido, pero el gold registra la colocación completa.
- Las 25 unidades fraseológicas del gold no pueden aparecer con el prompt elaborado, porque su criterio de exclusión deja afuera verbos y expresiones de enlace. Es una diferencia entre los criterios del prompt y los de la lista de referencia, no un error del modelo.
- Los tres términos nominales que ninguna prueba recuperó, de ninguna forma, son *enrolment*, *request* y *execution*: sustantivos de uso general que la exclusión de léxico general deja afuera.

### 4.6 Encabezados y fidelidad al texto

- Los encabezados solo generan error cuando se toman completos (*duration and revocation*, *governing law and form*). Otros sí están en el gold (*grant (of power)*, *authority before public bodies*), de modo que "es un encabezado" no sirve como criterio de exclusión.
- En el prompt simple, el modelo rehizo algunas formas: escribió *Several and Individually* (el texto dice *severally*) y *Federal Electoral Chamber and Secretariats*, que no está en el texto y fusiona *National Electoral Chamber* con *Federal Electoral Secretariats*. Para un glosario son un riesgo.
- El prompt elaborado conservó los errores tipográficos del original (*Commereial*, *Commision*, *Interational*), que habría que corregir al armar el glosario.

## 5. Análisis

- El prompt simple no es una alternativa viable. No produce una lista de términos y su resultado cambia por completo de una repetición a otra.
- El prompt elaborado produce una lista usable como material de partida, pero no reemplaza la extracción manual. Aproximadamente la mitad de sus candidatos coincide con el gold (55% en promedio), recupera 61 de los 100 términos en al menos una repetición y solo 36 de forma estable. Entre repeticiones, cambia alrededro del 40 % de los candidatos.
- Una parte importante de la distancia con el gold se explica por los criterios y no por el modelo: las 25 unidades fraseológicas que el prompt excluye, los 15 a 21 candidatos válidos por prueba que el gold no tiene (T8) y los límites que el gold decide de otra manera. Con criterios alineados, las cifras de precisión y de cobertura podrían ser distintas.
- Los errores que quedan son de dos clases. Los sistemáticos, en los límites (modificadores de más, núcleos truncados), son los que más trabajo le dan a la revisión manual, porque exigen corregir candidatos que parecen correctos. El ruido y las fusiones son más variables entre repeticiones.

## 6. Respuesta a la pregunta y limitaciones

Con los datos de calidad de este estudio, la respuesta es que **no conviene reemplazar** la extracción manual por Qwen. Podría servir como generador de candidatos que luego se revisan a mano, y eso depende de que el tiempo de revisión sea menor que el de extracción manual.

- **Revisión humana de los candidatos T8:** está pendiente y cambia la precisión de forma considerable (sección 4.1).
- **Una sola muestra:** se usó un único texto de unas 2000 palabras.Los resultados son una primera evidencia, no son generalizables a otros textos.
- **Servicio de terceros:** no se controla la versión ni la disponibilidad del modelo; solo se registraron los datos que muestra la interfaz.


## 7. Archivos

- `comparacion.xlsx`: resultados, candidatos con su clasificación, cobertura del gold, acuerdo entre repeticiones y errores.
- `prompts.md`: los dos prompts utilizados.
