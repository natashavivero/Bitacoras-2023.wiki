## Bitácora capacitación 4

Durante la capacitación de esta semana se entregaron nociones de la visión computacional. Se abordó el concepto de imagen, espacios de colores RGB y HSV, así como el procesamiento de imágenes básico. En este sentido, el desafío consistió en programar la cámara del Duckiebot tal que esta reconozca a un pato y lo encierre en un rectángulo.

Para completar la actividad, fue necesario modificar un template de Python. En este hubo que definir el color que se quería reconocer (amarillo), para lo cual usamos el espacio HSV. De la misma manera, hicimos que se encierre al pato en un rectángulo de color rosado.

Personalmente, lo que más se me dificultó del desafío fue entender qué era lo que había que modificar y para qué servía cada parámetro. A pesar de esto, el trabajo en equipo nos permitió completar la actividad en poco tiempo y de manera exitosa. Gracias a esto, tuvimos tiempo para mejorar el reconocimiento de un pato, ajustando el cuadrado para que encierre exclusivamente a este y no a otros objetos, mediante el uso de las operaciones **Erode** y **Dilate**.

En la capacitación logré comprender de manera más sólida el funcionamiento de los nodos, las suscripciones y publicaciones, que no me habían quedado tan claras; así como la idea del procesamiento de imágenes.