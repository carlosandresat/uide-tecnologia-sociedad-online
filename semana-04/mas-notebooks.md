# Más notebooks de IA: genéralos tú con una IA

**Tecnología y Sociedad · Semana 4 · Taller de IA**

En la sesión hicimos dos notebooks: **cáncer de mama** (aprendizaje supervisado) y **agrupar países** (aprendizaje no supervisado). Aquí tienes cuatro ideas más, cada una con un *prompt* listo para que una IA te genere el notebook. No es obligatorio ni se califica: es para quien quiera practicar el proceso completo con otros datos y otras preguntas éticas.

## Cómo usar estos prompts

1. **Elige una idea** y copia su prompt completo.
2. **Pégalo en una IA:** ChatGPT, Claude, Copilot o el asistente Gemini que trae Colab (el ícono ✨ del notebook).
3. **Lleva el código a Colab.**
   - Si la IA te da un archivo `.ipynb`, en Colab ve a **Archivo → Subir notebook**.
   - Si te da las celdas por separado, crea un notebook nuevo en https://colab.research.google.com y pégalas en orden, una por celda.
4. **Ejecuta todo** (Entorno de ejecución → Ejecutar todas).
5. **Interpreta como en la sesión.** La IA puede equivocarse: verifica que las cifras tengan sentido, que la matriz de confusión sume el total de datos de prueba y que el texto describa lo que de verdad muestran los resultados. Si algo falla, cópiale el error a la IA y pídele que lo corrija.

Todos los prompts piden el mismo proceso que vimos: **datos → separar → entrenar → predecir → evaluar → interpretar → pregunta ética**.

---

## Idea 1 · Dígitos escritos a mano (supervisado, red neuronal)

**Qué aprenderás:** cómo una red neuronal «lee» números escritos a mano, la idea que Yann LeCun llevó a una máquina. Verás qué dígitos se confunden entre sí.

```text
Actúa como docente de un curso universitario de Tecnología y Sociedad. Mis estudiantes saben Python básico, pero no son especialistas en IA. Genera un notebook de Google Colab en español, listo para ejecutar, que muestre el proceso completo del aprendizaje supervisado con una red neuronal.

Datos: el conjunto load_digits de scikit-learn (1797 imágenes de 8×8 píxeles de dígitos del 0 al 9 escritos a mano).

Requisitos técnicos:
- Usa solo bibliotecas que Colab ya trae: pandas, numpy, scikit-learn y matplotlib. No instales nada.
- Fija random_state=42 en todo lo que tenga azar, para que los resultados se repitan.
- Celdas de código cortas (menos de 15 líneas), con comentarios en español.
- Antes de cada celda de código, una celda de texto breve que explique qué hace y por qué, sin tecnicismos innecesarios.

Estructura del notebook (secciones numeradas):
1. Título, objetivo y una nota: «No necesitas entender cada línea; lo importante es el proceso».
2. Los datos: cuántas imágenes hay, cuántas de cada dígito, y una figura con 10 ejemplos y su etiqueta.
3. Separar en entrenamiento (75 %) y prueba (25 %), estratificado. Explica por qué no se evalúa con los mismos datos.
4. Entrenar una red neuronal MLPClassifier con dos capas ocultas (por ejemplo, 32 y 16 neuronas), con escalado previo en un pipeline. Explica las capas: entrada (64 píxeles), ocultas y salida (10 dígitos), y por qué una red con más de tres capas se considera aprendizaje profundo.
5. Predecir: muestra 8 imágenes de prueba con lo que dice la red y lo que eran en realidad.
6. Evaluar: exactitud y matriz de confusión de 10×10 dibujada. Explica cómo leerla y cuáles son los pares de dígitos que más se confunden.
7. Mostrar las imágenes que la red clasificó mal, con su predicción y su etiqueta real.
8. Celdas «🔎 Interpreta» con 2 o 3 preguntas para pensar sobre los resultados, y una celda «✋ Tu turno» que proponga cambiar el tamaño de las capas ocultas y comparar la exactitud.
9. Sección «⚖️ Preguntas éticas» con estas preguntas para discutir (no las respondas):
   - Si una máquina como esta leyera las actas de votación escritas a mano, ¿aceptarías un 97 % de exactitud? ¿Qué pasa con el 3 % restante?
   - Si la máquina se equivoca al leer un cheque o un examen, ¿quién es responsable?
   - ¿Debería una persona revisar siempre los casos en que la red está menos segura?
10. Cierre: explica que este modelo es IA estrecha (hace una sola tarea, no tiene conciencia) y propone un ejercicio final: escribir un párrafo sobre cuándo confiarías en una máquina para leer documentos importantes.

Entrega el notebook completo en formato .ipynb (JSON válido) o, si no puedes generar archivos, como una lista ordenada de celdas, indicando en cada una si es de texto o de código.
```

---

## Idea 2 · ¿A quién se le aprueba un crédito? (supervisado, sesgo y equidad)

**Qué aprenderás:** que un modelo puede tener buena exactitud global y, al mismo tiempo, equivocarse mucho más con un grupo de personas que con otro.

```text
Actúa como docente de un curso universitario de Tecnología y Sociedad. Mis estudiantes saben Python básico, pero no son especialistas en IA. Genera un notebook de Google Colab en español, listo para ejecutar, que muestre el proceso completo del aprendizaje supervisado y cómo detectar un sesgo en un modelo.

Datos: el conjunto «Adult» (censo de EE. UU. de 1994), cargado con sklearn.datasets.fetch_openml('adult', version=2, as_frame=True). La etiqueta indica si una persona gana más de 50 000 dólares al año. Úsalo como sustituto de una decisión de crédito: «el modelo decide a quién se le aprueba».

Requisitos técnicos:
- Usa solo bibliotecas que Colab ya trae: pandas, numpy, scikit-learn y matplotlib. No instales nada.
- Fija random_state=42 en todo lo que tenga azar.
- Celdas de código cortas (menos de 15 líneas), con comentarios en español.
- Antes de cada celda de código, una celda de texto breve que explique qué hace y por qué.
- Trata los valores faltantes y convierte las columnas de texto con un pipeline sencillo (OneHotEncoder para las categóricas y escalado para las numéricas). Explícalo en una frase, sin entrar en detalles.

Estructura del notebook (secciones numeradas):
1. Título, objetivo y una nota: «No necesitas entender cada línea; lo importante es el proceso».
2. Los datos: cuántas personas hay, qué columnas, y qué proporción gana más de 50 000 dólares, en total y por sexo.
3. Separar en entrenamiento (75 %) y prueba (25 %), estratificado.
4. Entrenar un árbol de decisión de profundidad máxima 6 (o una regresión logística). Explica qué hace el modelo en dos frases.
5. Evaluar: exactitud global y matriz de confusión.
6. Evaluar por grupo: calcula la exactitud, la tasa de aprobación (porcentaje de personas a las que el modelo dice «sí») y la tasa de falsos negativos para hombres y para mujeres por separado. Muéstralo en una tabla y en un gráfico de barras.
7. Experimento: entrena el mismo modelo **sin** la columna «sex» y repite la evaluación por grupo. Explica por qué el sesgo no desaparece del todo: otras columnas, como la ocupación, las horas trabajadas o el estado civil, se relacionan con el sexo.
8. Celdas «🔎 Interpreta» con 2 o 3 preguntas, y una celda «✋ Tu turno» que proponga repetir el análisis por raza («race») en lugar de por sexo.
9. Sección «⚖️ Preguntas éticas» con estas preguntas para discutir (no las respondas):
   - Si el modelo aprueba menos créditos a las mujeres porque así eran los datos de 1994, ¿el modelo es injusto o solo refleja una sociedad injusta?
   - ¿Basta con quitar la columna del sexo para que un modelo sea justo?
   - ¿Debería un banco poder usar un modelo así? ¿Qué debería poder exigir la persona a la que se le niega el crédito?
10. Cierre: explica que este modelo es IA estrecha y propone un ejercicio final: escribir un párrafo sobre qué reglas pondrías al uso de algoritmos para aprobar créditos en Ecuador.

Entrega el notebook completo en formato .ipynb (JSON válido) o, si no puedes generar archivos, como una lista ordenada de celdas, indicando en cada una si es de texto o de código.
```

---

## Idea 3 · Segmentar clientes (no supervisado)

**Qué aprenderás:** cómo una empresa puede agrupar a sus clientes por lo que compran, sin que nadie le diga qué grupos existen, y qué implica eso para tu privacidad.

```text
Actúa como docente de un curso universitario de Tecnología y Sociedad. Mis estudiantes saben Python básico, pero no son especialistas en IA. Genera un notebook de Google Colab en español, listo para ejecutar, que muestre el proceso completo del aprendizaje no supervisado con K-Means.

Datos: el conjunto «Wholesale customers» del repositorio UCI (440 clientes de un distribuidor mayorista en Portugal, con su gasto anual en productos frescos, lácteos, abarrotes, congelados, detergentes y papel, y delicatessen). Cárgalo con pandas desde la URL de UCI: https://archive.ics.uci.edu/ml/machine-learning-databases/00292/Wholesale%20customers%20data.csv. Si la URL falla, indica cómo descargar el archivo desde https://archive.ics.uci.edu/dataset/292/wholesale+customers y subirlo a Colab.

Requisitos técnicos:
- Usa solo bibliotecas que Colab ya trae: pandas, numpy, scikit-learn y matplotlib. No instales nada.
- Fija random_state=42 en todo lo que tenga azar.
- Celdas de código cortas (menos de 15 líneas), con comentarios en español.
- Antes de cada celda de código, una celda de texto breve que explique qué hace y por qué.

Estructura del notebook (secciones numeradas):
1. Título, objetivo y una nota: «No necesitas entender cada línea; lo importante es el proceso».
2. Los datos: cuántos clientes, qué columnas de gasto, y estadísticas básicas. Explica por qué es aprendizaje no supervisado: no hay ninguna columna que diga a qué grupo pertenece cada cliente. No uses las columnas «Channel» ni «Region» para agrupar.
3. Preparar: aplica el logaritmo al gasto (hay clientes que gastan muchísimo más que otros) y escala las variables. Explícalo en dos frases.
4. Elegir el número de grupos: gráfico del codo (inercia) y tabla de silueta para k de 2 a 6. Explica cómo se lee cada uno.
5. Agrupar con K-Means con el k elegido y mostrar cuántos clientes hay en cada grupo.
6. Interpretar: tabla con el gasto medio de cada grupo en cada categoría y un gráfico de barras. Propón un nombre para cada grupo y aclara que ponerle nombre es trabajo humano, no del algoritmo.
7. Comparar los grupos con la columna «Channel» (hoteles y restaurantes frente a tiendas): ¿el algoritmo encontró algo parecido sin saberlo?
8. Celdas «🔎 Interpreta» con 2 o 3 preguntas, y una celda «✋ Tu turno» que proponga cambiar k y ver cómo cambian los grupos.
9. Sección «⚖️ Preguntas éticas» con estas preguntas para discutir (no las respondas):
   - ¿Está bien que una empresa te clasifique por lo que compras para mostrarte precios o publicidad distintos?
   - ¿Qué datos tuyos podrían usar las tiendas, las apps de comida o las plataformas de música para agruparte? ¿Diste permiso?
   - Si un grupo se etiqueta como «clientes poco rentables», ¿qué consecuencias podría tener para esas personas?
10. Cierre: explica que K-Means es IA estrecha y propone un ejercicio final: escribir un párrafo sobre qué límites pondrías al uso de tus datos de compra.

Entrega el notebook completo en formato .ipynb (JSON válido) o, si no puedes generar archivos, como una lista ordenada de celdas, indicando en cada una si es de texto o de código.
```

---

## Idea 4 · Agrupar dígitos sin etiquetas (no supervisado, reducción de dimensionalidad)

**Qué aprenderás:** las tres aplicaciones del aprendizaje no supervisado en un mismo ejemplo: reducir dimensiones, encontrar patrones y agrupar. Y qué pasa cuando comparas los grupos con la respuesta real que el algoritmo nunca vio.

```text
Actúa como docente de un curso universitario de Tecnología y Sociedad. Mis estudiantes saben Python básico, pero no son especialistas en IA. Genera un notebook de Google Colab en español, listo para ejecutar, que muestre el aprendizaje no supervisado con reducción de dimensionalidad y agrupación.

Datos: el conjunto load_digits de scikit-learn (1797 imágenes de 8×8 píxeles de dígitos del 0 al 9). La idea central: usaremos las imágenes SIN mirar sus etiquetas, y solo al final las revelaremos para comparar.

Requisitos técnicos:
- Usa solo bibliotecas que Colab ya trae: pandas, numpy, scikit-learn y matplotlib. No instales nada.
- Fija random_state=42 en todo lo que tenga azar.
- Celdas de código cortas (menos de 15 líneas), con comentarios en español.
- Antes de cada celda de código, una celda de texto breve que explique qué hace y por qué.

Estructura del notebook (secciones numeradas):
1. Título, objetivo y una nota: «No necesitas entender cada línea; lo importante es el proceso».
2. Los datos: muestra 10 imágenes. Explica que cada imagen tiene 64 números (64 dimensiones) y que vamos a ignorar las etiquetas.
3. Reducir la dimensionalidad con PCA, de 64 a 2 dimensiones. Dibuja los 1797 puntos en un plano, todos del mismo color. Explica qué se gana y qué se pierde (muestra el porcentaje de varianza que se conserva).
4. Agrupar con K-Means en 10 grupos (sobre los datos escalados de 64 dimensiones) y dibujar el mismo plano coloreado por grupo.
5. Evaluar sin etiquetas: la silueta.
6. Revelar las etiquetas: dibuja el plano coloreado por el dígito real y calcula cuánto coinciden los grupos con los dígitos (por ejemplo, con adjusted_rand_score y una tabla de qué dígito predomina en cada grupo).
7. Muestra algunas imágenes de un grupo que mezcle dígitos distintos y explica por qué el algoritmo los juntó.
8. Celdas «🔎 Interpreta» con 2 o 3 preguntas, y una celda «✋ Tu turno» que proponga cambiar el número de grupos.
9. Sección «⚖️ Preguntas éticas» con estas preguntas para discutir (no las respondas):
   - Si en vez de dígitos fueran personas, ¿qué pasa cuando un algoritmo crea grupos que nadie definió y luego alguien les pone nombre, como «estudiantes en riesgo» o «clientes problemáticos»?
   - ¿Quién debería revisar que esos grupos tengan sentido antes de tomar decisiones con ellos?
   - Al reducir 64 dimensiones a 2 se pierde información. ¿Qué información se pierde cuando resumimos a una persona en pocos números?
10. Cierre: explica que PCA y K-Means son IA estrecha y propone un ejercicio final: escribir un párrafo sobre la diferencia entre lo que el algoritmo encontró y lo que una persona interpreta.

Entrega el notebook completo en formato .ipynb (JSON válido) o, si no puedes generar archivos, como una lista ordenada de celdas, indicando en cada una si es de texto o de código.
```
