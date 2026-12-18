# ¿Qué une a los libros que lee la misma gente? Una red de 10.000 libros de Goodreads

> Basado en un trabajo grupal de la materia **Redes Complejas** (Maestría en Ciencia de Datos, ITBA), hecho con Victoria Balbi, Franco Vasti y Rodrigo Weiss con la guia de Carlos Sarraute y Leonardo Ermann.
> Esta versión retoma una parte de ese análisis y lo amplía con el mapa de comunidades, los libros puente, el experimento de quitarlos y la predicción de la etiqueta juvenil.

> Análisis de redes sobre 6 millones de calificaciones de Goodreads: comunidades de lectores, libros puente y predicción en grafos.

## La pregunta

En Goodreads, millones de personas califican los libros que leen. Si unimos dos libros cada vez que a las mismas personas les gustaron los dos, se forma una red, y en esa red aparecen grupos.

¿Esos grupos de libros se forman por género literario, o por alguna característica de los lectores que los eligen?

## Dos fuentes de información, independientes

- **Las calificaciones** (quién leyó qué) arman la **red**: cada libro es un nodo, y dos libros se unen cuando muchas personas les pusieron 4 o 5 estrellas a los dos, más de lo esperable por azar.
- **Las etiquetas** que los usuarios ponen en Goodreads (*fantasy*, *romance*, *young-adult*...) dan el **género** de cada libro y si está **etiquetado como juvenil**.

## Cómo se responde

Para encontrar los grupos usamos **Louvain**, un algoritmo de detección de comunidades: busca grupos de libros que están mucho más conectados entre sí que con el resto de la red. Solo mira qué libros comparten lectores; nunca ve los géneros.

Por eso, comparar sus comunidades con las etiquetas de género funciona como prueba: si los lectores agruparan los libros por género, cada comunidad sería de un solo género. Si no lo es, los une otra cosa.

## Datos y método

- **Datos:** [goodbooks-10k](https://github.com/zygmuntz/goodbooks-10k), con 6 millones de calificaciones de 53.000 lectores sobre los 10.000 libros más populares de Goodreads.
- **Red cruda:** casi 10.000 libros y 6 millones de vínculos. Un libro tiene más conexiones cuanto más lectores tiene (correlación 0,99): mide popularidad, no gusto.
- **Filtrado:** cada libro conserva sus 7 vecinos más parecidos según el **índice de Jaccard** (lectores en común sobre lectores de alguno de los dos). Además, cada vínculo tiene que pasar un **test hipergeométrico** con corrección de Bonferroni. Quedan 45.101 vínculos, y la correlación con la popularidad baja a 0,56.
- **Comunidades:** Louvain encuentra 259 comunidades, con modularidad 0,96, y se numeran por tamaño: la Comunidad 1 es la más grande. Son **estables**: corriéndolo con otras semillas se obtienen particiones casi iguales (NMI ≈ 0,93).

## Resultados, en cuatro gráficos

### 1. El mapa de los lectores

![Mapa de comunidades](figures/01_mapa_comunidades.png)

**Cómo leerlo:**
- Cada **lazo** es una comunidad que encontró Louvain. Arriba figuran su número, cuántos libros tiene y qué porcentaje está etiquetado como juvenil. Los lazos negros son comunidades donde la mayoría de los libros están etiquetados como juveniles.
- El **color de cada punto** es el género según las etiquetas.
- Las **líneas grises** unen comunidades: más gruesas cuantos más vínculos comparten.
- Las **estrellas** son los **libros puente**, los que más conectan zonas distintas de la red. Se miden con la centralidad de intermediación (*betweenness*).

**Qué hay en cada comunidad** (cada libro pertenece a una sola comunidad, así que los libros no se repiten entre filas):

| Comunidad | Libros | % juveniles | Género principal | Sus 3 libros más leídos |
|---|---|---|---|---|
| 1 | 1174 | 5% | ficción histórica (31%) | *The Help* · *The Girl with the Dragon Tattoo* · *The Kite Runner* |
| 2 | 642 | 9% | clásicos (71%) | *To Kill a Mockingbird* · *1984* · *Pride and Prejudice* |
| 3 | 544 | 1% | no ficción (51%) | *Freakonomics* · *Outliers* · *The Tipping Point* |
| 4 | 389 | 93% | ciencia ficción (35%) | *The Perks of Being a Wallflower* · *Looking for Alaska* · *Eleanor & Park* |
| 5 | 383 | 31% | romance (96%) | *Fifty Shades of Grey* · *Fifty Shades Darker* · *Fifty Shades Freed* |
| 6 | 307 | 1% | no ficción (82%) | *Me Talk Pretty One Day* · *Into the Wild* · *Into Thin Air* |
| 7 | 289 | 13% | infantil (90%) | *Charlotte's Web* · *Where the Sidewalk Ends* · *A Wrinkle in Time* |
| 8 | 281 | 6% | ciencia ficción (83%) | *Foundation* · *The Time Machine* · *Do Androids Dream of Electric Sheep?* |
| 9 | 273 | 79% | infantil (52%) | *Holes* · *Bridge to Terabithia* · *Where the Red Fern Grows* |
| 10 | 224 | 1% | filosofía/religión (64%) | *The Screwtape Letters* · *The Shack* · *The Hiding Place* |
| 11 | 189 | 2% | romance (94%) | *Confessions of a Shopaholic* · *Something Borrowed* · *Good in Bed* |
| 12 | 187 | 94% | fantasía (49%) | *Hush, Hush* · *Beautiful Creatures* · *Marked* |
| 23 | 103 | 76% | fantasía (57%) | *The Hunger Games* · *Harry Potter and the Sorcerer's Stone* · *Harry Potter and the Prisoner of Azkaban* |

**Qué muestra:** algunas comunidades son de un solo color, como el romance de la 5 y la 11, el infantil de la 7 o la ciencia ficción clásica de la 8. Otras mezclan varios géneros. La Comunidad 5 (*Fifty Shades*) queda aislada: sus lectores casi no leen el resto.

### 2. ¿Cada comunidad es un género?

![Géneros por comunidad](figures/02_generos_por_comunidad.png)

**Cómo leerlo:** cada fila es una comunidad, con el mismo número que en el mapa.

- **Panel izquierdo:** la barra completa es el 100% de sus libros, partida según el género de sus etiquetas. "Mezcla ≈ N géneros" resume cuánto mezcla cada una. Sale de la **entropía de Shannon**: 1 equivale a un solo género, y 5 a tanta mezcla como cinco géneros en partes iguales.
- **Panel derecho:** qué porcentaje de la comunidad son libros etiquetados como juveniles. En negro, las comunidades donde son mayoría.
- La fila marcada *(gráfico 3)* es la que se ve de cerca en el gráfico siguiente.

**Qué muestra:** las comunidades de un solo género son todas de lectores adultos. Las cuatro comunidades juveniles (4, 9, 12 y 23), en cambio, mezclan entre 3 y 5 géneros: ninguna es de un solo género. Entre las adultas también hay mezcla, sobre todo en la más grande (Comunidad 1, ficción general).

En números, la coincidencia entre comunidades y géneros es 0,47 (NMI, de 0 a 1). Si al género se le suma la etiqueta juvenil, sube a 0,51.

### 3. Una comunidad de cerca: los mismos lectores, tres géneros

![Comunidad: lectores vs etiquetas](figures/03_comunidad_red_vs_etiquetas.png)

**Cómo leerlo:** son 250 libros de la Comunidad 4 (los más leídos de sus 389), dibujados dos veces en la misma posición.
- **Izquierda:** cómo los agrupa el algoritmo de Louvain según los lectores que comparten. Es una sola comunidad, toda conectada.
- **Derecha:** cómo los describen sus etiquetas. Hay fantasía arriba (*Throne of Glass*), ciencia ficción distópica a la derecha (*Uglies*, *Matched*) y romance contemporáneo a la izquierda (*Eleanor & Park*, *The Perks of Being a Wallflower*).

**Qué muestra:** para las etiquetas son tres géneros; para los lectores, un solo grupo. Lo que comparten es el público: el 97% son libros etiquetados como juveniles, contra el 21% en toda la red.

**El hallazgo:** el algoritmo agrupa estos libros porque los eligen las mismas personas, pero sus etiquetas los ubican en géneros distintos. Es decir, hay un mismo grupo de lectores que lee fantasía, ciencia ficción y romance a la vez. Para estos lectores, lo que define qué leen no es el género, sino que el libro esté escrito para su edad.

### 4. ¿Qué pasa si sacamos los libros puente?

![Romper puentes](figures/04_romper_puentes.png)

**Cómo leerlo:** se sacan libros de la red de a poco, con tres criterios distintos, y se mide cuántos vínculos **entre comunidades** siguen en pie.

**Qué muestra:** sacando el 10% de los libros, los puentes cortan cerca de la mitad de los vínculos entre comunidades; los más leídos, un tercio; y los libros al azar, menos de un quinto. Los puentes son libros conocidos, pero **no necesariamente los más leídos**: de los 100 mejores puentes, solo 13 están entre los 100 libros más leídos.

Mirando qué comunidades conectan, aparecen tres tipos de libros puente:
- **Entre géneros:** *Dune* une a lectores de clásicos y de ciencia ficción; *World War Z* conecta cómics, terror y ciencia ficción.
- **Entre edades:** *Holes* o *Wonder* conectan lectores de libros infantiles, juveniles y adultos.
- **Puertas de entrada a sagas masivas:** *Twilight* o *Harry Potter* conectan su saga con lectores de otras comunidades.

Muchos de estos libros tienen adaptación al cine, pero el dataset no tiene esa información, así que queda como hipótesis.

**Para qué sirve:** los libros puente son las "puertas" por donde los lectores de una comunidad pasan a otra cercana. Por ejemplo, *Dune* une a lectores de clásicos con lectores de ciencia ficción. En un recomendador, un libro puente es buen candidato para sugerirle a alguien que quiere salir de lo que lee siempre, sin alejarse demasiado de sus gustos.

### Además: la red adivina qué libros están etiquetados como juveniles

El dataset no tiene la edad de los lectores; lo que sí tiene es qué libros fueron etiquetados como juveniles (*young adult*). La prueba es esta: para cada libro se tapa su propia etiqueta y se miran solo sus vecinos en la red, los libros que les gustan a sus mismos lectores. El puntaje es qué proporción de esos vecinos está etiquetada como juvenil.

Ese puntaje adivina la etiqueta del libro casi siempre: AUC = 0,97. Es decir, tomando al azar un libro juvenil y uno que no lo es, el 97% de las veces el juvenil tiene el puntaje más alto (0,5 sería azar). Los lectores de libros juveniles leen, sobre todo, otros libros juveniles.


## Conclusión

Las etiquetas dicen cómo **describen** los lectores a un libro; las comunidades muestran cómo **leen**. Coinciden en parte, y donde no coinciden aparece la edad del público como organizador de la lectura.

Ninguna de las dos es la verdad: que la red prediga la etiqueta juvenil, y que las comunidades sean estables, da validez a ambas.

**Limitaciones:**
- Solo están los 10.000 libros más calificados.
- Cada libro tiene un único género, y la etiqueta juvenil depende de quién etiqueta.
- Los umbrales (4 estrellas, 31 lectores, 5 lectores en común, K = 7 vecinos) se eligieron probando distintas combinaciones en el trabajo original; con otros valores, la red cambia.
- La betweenness es una estimación, calculada con 1.000 libros de origen.
- La red es estática: el dataset no tiene fechas de lectura.

**Próximos pasos:** usar *embeddings* de grafo (node2vec) o redes neuronales de grafos para predecir género y edad juntos, y usar la red para recomendar libros.

## Cómo correrlo

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jigarcia-2/goodreads-book-network/blob/main/goodbooks_red_resumen.ipynb)

En Colab, usá *Entorno de ejecución → Ejecutar todas*:
- La primera celda instala lo necesario para exportar los gráficos.
- Los gráficos son interactivos: al pasar el mouse sobre un libro aparece su título.
- La última celda descarga las figuras en PNG, dentro de un `.zip`.

En local:

```bash
pip install pandas numpy scipy networkx matplotlib scikit-learn plotly kaleido
jupyter notebook goodbooks_red_resumen.ipynb
```

El notebook descarga los datos solo y guarda las figuras en `figures/`. Tarda unos 15 minutos, sobre todo por el test estadístico del filtrado.

## Archivos

```
goodbooks_red_resumen.ipynb   notebook con el análisis y los resultados
figures/                      los cuatro gráficos de este README
```
