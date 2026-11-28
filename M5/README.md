# Extracción terminológica en textos jurídicos en español con Qwen (CCAD-UNC)

Prueba de viabilidad para evaluar si un modelo abierto alojado en infraestructura universitaria puede reemplazar el procedimiento manual de extracción terminológica en textos jurídicos en español.

## Contexto y necesidad

Una traductora jurídica necesita extraer la terminología de un texto antes de traducirlo, para armar glosarios y memorias de traducción. Hoy lo hace de forma manual, lo que consume mucho tiempo.

Las herramientas disponibles varían en calidad, costo, privacidad de los datos y curva de aprendizaje. Como los textos jurídicos pueden ser confidenciales, importa saber dónde se procesan. Un modelo abierto alojado en una infraestructura universitaria (CCAD-UNC) podría ser una alternativa a las herramientas comerciales en la nube, pero falta saber si rinde lo suficiente en esta tarea.

## Pregunta de investigación

> ¿Conviene reemplazar el procedimiento actual de extracción terminológica manual por Qwen, un modelo abierto alojado en el servicio de chat de CCAD-UNC, para extraer los términos de un texto jurídico en español, según su coincidencia con una lista de referencia elaborada manualmente?

## Alcance

**Objetivo de la prueba:** determinar si el modelo del servicio institucional es una alternativa viable al procedimiento actual para extraer terminología de un texto jurídico, en cuanto a calidad del resultado y condiciones de uso.

**Quedan fuera:**

- Extracción bilingüe y equivalentes.
- Definiciones y fichas terminológicas.
- Otros modelos.
- Otros géneros textuales o lenguas.
- Integración con herramientas de traducción asistida.

## Modelo

- **Modelo:** Qwen3.8, accesible desde el servicio de chat de CCAD-UNC ([chat.ccad.unc.edu.ar](https://chat.ccad.unc.edu.ar)).
- **Justificación:**
  - Es uno de los modelos al que se tiene acceso hoy, sin costo.
  - Es un modelo abierto con soporte multilingüe, incluido el español.
  - No se encontraron evaluaciones publicadas sobre extracción terminológica jurídica en español con este modelo, por lo que la prueba puede aportar este tipo de evidencia.
- **Privacidad:** está alojado en infraestructura universitaria, por lo que los textos no se envían a un proveedor comercial externo.
- **Limitaciones:** al ser un servicio de terceros, no se controla el hardware ni la disponibilidad.
- **Trazabilidad:** se registran la versión mostrada y la fecha de cada prueba, y los parámetros solo si la interfaz permite configurarlos.

## Datos

- **Origen:** un texto jurídico en inglés.
- **Condiciones de uso:** deben comprobarse antes de usar el texto (si es un texto de un cliente, debe anonimizarse)
- **Confidencialidad:** como el texto se envía a un servidor, se evita el material confidencial o con datos personales. Si se encontrara información sensible, se realiza primero una anonimización (reemplazo de nombres propios, direcciones, documentos, etc.).
- **Viabilidad:** el texto existe hoy y está en un formato que puede pegarse o cargarse en la interfaz.
- **Volumen:** 1075 palabras, divididas en 3 fragmentos. Es lo que puede anotarse manualmente en el plazo disponible.

## Método

1. **Preparación del texto:** seleccionarlo, limpiarlo y dividirlo en fragmentos que entren en la ventana de contexto del modelo. Además, llevar adelante el proceso de anonimización.
2. **Lista de referencia:** extraer los términos manualmente con criterios escritos (qué cuenta como término, unidades poliléxicas, variantes).
3. **Procedimiento actual:** ejecutarlo sobre los mismos fragmentos y registrar el tiempo.
4. **Diseño de prompts:** dos versiones.
   - Un prompt simple.
   - Un prompt elaborado, con definición de término, criterios de exclusión y formato de salida (lista).
5. **Ejecución:** correr cada prompt en la interfaz de chat, en una conversación nueva por fragmento, con 3 repeticiones para observar la variabilidad. Copiar las respuestas a una hoja de cálculo.
6. **Normalización y comparación:** normalizar las listas resultantes y compararlas con la referencia.
7. **Análisis de errores:** clasificarlos e interpretarlos desde el punto de vista lingüístico y terminológico.

## Línea base

- **Procedimiento actual:** descripto según calidad del resultado, tiempo, costo, privacidad de los datos, curva de aprendizaje y formatos admitidos.
- **Referencia para puntuar:** la lista de términos elaborada manualmente.
- **Comparación entre prompts:** el prompt simple sirve de punto de comparación para el prompt elaborado.

## Evaluación

**Cuantitativa**

- Precisión.
- Coincidencia entre las 3 repeticiones.
- Tiempo por 500 palabras frente a la línea base.

**Cualitativa**

- Tipos de error:
  - ruido léxico general;
  - límites incorrectos de término;
  - unidades poliléxicas fragmentadas;
  - omisiones de términos poco frecuentes.
- Revisión humana de los candidatos que no están en la referencia, por si algunos son aciertos.

## Estructura del repositorio

> Ajustar según los archivos que finalmente se suban.

```
.
├── README.md
├── datos/          # texto fuente (fragmentos) y lista de referencia
├── prompts/        # prompt simple y prompt elaborado
├── resultados/     # respuestas del modelo por fragmento y repetición
└── analisis/       # hoja de cálculo de comparación y clasificación de errores
```

## Registro de pruebas

| Fecha | Versión del modelo mostrada | Prompt | Fragmento | Repetición | Parámetros |
|-------|-----------------------------|--------|-----------|------------|------------|
|       |                             |        |           |            |            |


