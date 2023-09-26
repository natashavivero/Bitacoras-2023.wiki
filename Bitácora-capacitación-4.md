## Bitácora capacitación 4

Durante la capacitación de esta semana se entregaron nociones de la visión computacional, explicando el concepto de imagen, los espacios de colores RGB y HSV, y procesamiento de imágenes básico. En este sentido, el desafío consistió en programar la cámara del Duckiebot tal que esta reconozca a un pato y lo encierre en un rectángulo.

Para completar la actividad, fue necesario modificar un template de Python. En este hubo que definir el color que se quería reconocer (amarillo), para lo cual usamos el espacio HSV. De la misma manera, hicimos que se encierre al pato en un rectángulo de color rosado.

Personalmente, lo que más se me dificultó del desafío fue entender qué era lo que había que modificar y para qué servía cada parámetro. A pesar de esto, como grupo logramos completar la actividad en poco tiempo y de manera exitosa. Gracias a esto, tuvimos tiempo para mejorar el reconocimiento de un pato, tal que el cuadrado lo encierre solo a este y no a otros objetos, mediante el uso de las operaciones **Erode** y **Dilate**.

En la capacitación logré comprender mejor el funcionamiento de los nodos, las suscripciones y publicaciones, que no me habían quedado tan claras; así como la idea del procesamiento de imágenes.