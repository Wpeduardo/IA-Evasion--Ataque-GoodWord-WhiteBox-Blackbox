# Ataque de evasión GoodWords contra un clasificador de sentimiento

Implementación en Python del ataque **GoodWords** contra un clasificador Naive Bayes de reseñas de películas, en modalidades *white-box* y *black-box*. El ataque agrega palabras a una reseña, sin modificar su contenido original, para que el modelo la asigne a la clase contraria.

Trabajo realizado como parte del path **AI Red Teamer** de Hack The Box Academy, en un entorno de laboratorio autorizado.

## Resultados

| Modalidad | Objetivo | Reseñas evadidas | Palabras agregadas |
|---|---|---|---|
| White-box | `positive` → `negative` | **10 de 10** | Entre 10 y 30 |
| Black-box | `negative` → `positive` | **10 de 10** | 40 como máximo |

## Cómo funciona

Naive Bayes asume que las palabras son independientes entre sí, por lo que cada una suma evidencia a favor de una clase. Si se agregan suficientes palabras asociadas a la clase objetivo, esa evidencia supera a la del texto original.

### White-box

Con acceso a los parámetros del modelo, las palabras se ordenan según la razón entre sus probabilidades en cada clase:

```
puntaje(palabra) = P(palabra | clase objetivo) / P(palabra | clase real)
```

Luego se agregan las de mayor puntaje a cada reseña positiva, en cantidades crecientes, hasta que el modelo la clasifica como negativa. No se requieren consultas de exploración.

### Black-box

Solo se dispone de las probabilidades que devuelve el modelo, con un presupuesto de 1,000 consultas para la búsqueda de palabras.

1. **Preprocesamiento:** se limpian 1,000 reseñas positivas y 1,000 negativas del dataset público [IMDB Dataset of 50K Movie Reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews). Se eliminan etiquetas HTML, signos y stop words, conservando las negaciones.
2. **Selección de candidatas:** se eligen las 170 palabras más características de las reseñas positivas, según la razón entre sus frecuencias en ambas clases. Se complementan con 20 palabras elegidas según el conocimiento del dominio, es decir, términos que suelen aparecer en reseñas positivas de películas (p. ej., `superb`, `flawless` o `captivating`).

   ```
   razon(palabra) = (apariciones en positivas + 1) / (apariciones en negativas + 1)
   ```

3. **Exploración:** se mide cuánto reduce cada candidata la probabilidad de la clase real, sobre una misma reseña.
4. **Explotación:** se vuelven a evaluar las 15 mejores y se actualizan sus puntajes con una media móvil exponencial.
5. **Combinaciones:** se buscan pares y tríos con sinergia entre las mejores palabras.
6. **Evasión:** se agregan las palabras mejor puntuadas a cada reseña negativa, en cantidades crecientes, hasta que el modelo la clasifica como positiva.

La evasión final se logró con el ranking de palabras individuales, sin necesidad de las combinaciones.

## Hallazgos

El enfoque black-box inicial solo evadía 3 de las 10 reseñas. Estos cambios permitieron llegar a 10:

- **Medir todas las candidatas sobre una misma reseña no saturada.** Cuando el modelo asigna una probabilidad cercana a 1, una palabra útil parece no tener efecto. Al elegir reseñas al azar, los puntajes no eran comparables.
- **Aumentar la exploración.** Con ε = 0.2 solo se evaluaban unas 45 de 120 candidatas. Con ε = 1.0 en la primera fase se evaluaron todas.
- **Comparar frecuencias entre clases.** Las palabras más frecuentes en las reseñas positivas suelen abundar también en las negativas, por lo que aportan poco.

Las palabras más efectivas no fueron elogios, sino nombres propios como `matthau` o `lupino`. El modelo aprende correlaciones de sus datos de entrenamiento, no el significado de las palabras.

## Mitigaciones

- No exponer probabilidades exactas: devolver solo la etiqueta o valores redondeados.
- Limitar la frecuencia de consultas y detectar secuencias de textos casi idénticos.
- Excluir los nombres propios del vocabulario para reducir correlaciones espurias.
- Incluir ejemplos adversariales en el entrenamiento.
- Usar modelos que consideren el contexto y detectar palabras agregadas sin relación con el texto.


## Dataset

El enfoque black-box utiliza el [IMDB Dataset of 50K Movie Reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews), disponible en Kaggle, para identificar las palabras más características de las reseñas positivas frente a las negativas. Las columnas utilizadas son `review` y `sentiment` (`positive` o `negative`).

El archivo no se incluye en este repositorio. Debe descargarse desde Kaggle y guardarse como `dataset.csv`.

## Uso

1. Abrir `Evasion-Goodword-Attack.ipynb` en Jupyter.
2. Reemplazar la URL por la dirección de una instancia de laboratorio propia.
3. Descargar el dataset e indicar la ruta de `dataset.csv`.
4. Ejecutar las celdas en orden.

> **Advertencia:** los archivos `.pkl` pueden ejecutar código al cargarse. Solo deben abrirse si provienen de una fuente confiable.

## Uso responsable

Este repositorio tiene fines educativos. Las técnicas deben aplicarse únicamente en sistemas propios o con autorización expresa.

## Autor

Eduardo Ramirez · [GitHub](https://github.com/Wpeduardo) · [Sitio web](https://wpeduardo.github.io/)
