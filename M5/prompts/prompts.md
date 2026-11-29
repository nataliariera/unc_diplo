# Prompts para la extracción terminológica

Reemplazar `[FRAGMENTO]` por el texto del fragmento. Usar una conversación nueva por fragmento y por repetición.

## Prompt 1: simple

```
Extraé los términos de este texto jurídico.

[FRAGMENTO]
```

## Prompt 2: elaborado

```
Sos un terminólogo especializado en derecho. Vas a extraer candidatos a término de un texto jurídico en inglés, para armar un glosario previo a una traducción al español.

DEFINICIÓN DE TÉRMINO
Un término es una palabra o una unidad de varias palabras que designa un concepto propio del ámbito jurídico (instituciones, actos, figuras, procedimientos, sujetos, derechos, obligaciones, sanciones, etc.) y cuyo sentido en este texto depende de ese ámbito.

QUÉ INCLUIR
- Unidades de una sola palabra (por ejemplo: "usufructo").
- Unidades poliléxicas completas, con su núcleo y los modificadores que forman parte de la denominación (por ejemplo: "acción de amparo"). No las dividas en palabras sueltas.
- Cada variante que aparezca en el texto (sigla, forma desarrollada, variante gráfica o formal), como entrada separada.
- Términos que aparecen una sola vez, no solo los repetidos.

QUÉ EXCLUIR
- Palabras de la lengua general sin valor jurídico específico (por ejemplo: "persona", "día", "lugar"), salvo que formen parte de una unidad poliléxica terminológica.
- Verbos y expresiones de enlace propios de la redacción normativa ("establécese", "de acuerdo con", "a los efectos de").
- Nombres propios de personas, lugares y organismos específicos.
- Números, fechas, números de artículos, leyes o expedientes.
- Palabras gramaticales y fragmentos que no sean una unidad completa.

FORMATO DE SALIDA
- Devolvé solo una lista, un término por línea, sin numeración, sin viñetas y sin explicaciones ni comentarios.
- Escribí cada término tal como aparece en el texto, en minúscula, salvo siglas. En caso de que sea el nombre de un organismo o institución, capitalizá los sustantivos.
- No repitas términos.
- Si no encontrás ningún término, respondé: SIN TÉRMINOS.

TEXTO
"""
[FRAGMENTO]
"""
```
