# Bitácora 7

En la séptima capacitación se enseñó la definición de Machine Learning, sus aplicaciones, tipos de algoritmos y las metodologías que se usan, además de sus respectivas limitaciones. Al final, se presentaron los 10 proyectos a elegir para trabajar el resto del semestre. Dada la extensión de la clase teórica, no hubo tiempo para trabajar con el Duckiebot, por lo que el desafío de la capacitación anterior y el que correspondía a esta semana se dejó para la próxima.

Durante la octava capacitación, se realizó el desafío de la semana anterior: Implementar un detector de patos, usando un algoritmo de machine learning. Para realizar esto, lo primero que se hizo fue importar el cascade, para luego realizar un cambio de la imagen a una escala de grises y publicar esta imagen en la cámara, para que esta realice lo mismo que se había hecho antes (identificar a un pato y encerrarlo en un cuadro). 

Logramos terminar este desafío sin mayores complicaciones. Así, nos quedó tiempo para finalizar el desafío que nos quedó pendiente de la capacitación 6, que era hacer que el Duckiebot frene al ver a un pato frente a él, con la posibilidad de retroceder y girar, para que no lo atropelle. Descrubrimos que el error era que no estábamos accediendo a la distancia como un número, sino que como otro tipo de dato, por lo que al querer hacer uso de este, no lo reconocía como se esperaba. Lo solucionamos accediendo a "data", y nuestro código funcionó bien, con lo que completamos la actividad.

Además, se repartieron los proyectos con los que se trabajará el resto de las capacitaciones. En nuestro caso (Grupo 9) nos tocó "Clasificación de aves de humedal", proyecto que consistirá en utilizar machine learning para la detección de aves de humedal. Tuvimos una reunión con los tutores del proyecto, y nos organizamos para la creación de la carta gantt y la coordinación de la reunión con la contraparte (Reintegrando Humedales).

En este sentido, aprendí sobre machine learning y cómo utilizarla para detectar objetos, lo cual será crucial a la hora de desarrollar nuestro proyecto, y comprendí cómo implementar un sistema de autonomía de nivel 3.
