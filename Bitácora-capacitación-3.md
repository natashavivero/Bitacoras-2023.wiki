# Bitácora capacitación 3

Durante la tercera capacitación se hizo un repaso de **ROS** y de los conceptos importantes aprendidos.

El desafío de la semana consistió en programar al robot, tal que este pudiera avanzar, retroceder y girar mediante el uso de un control de Xbox. Para esto, se modificó el archivo de Python que contenía el código, siguiendo las instrucciones que se entregaron. Se creó un nodo de ROS que se suscribiera al tópico donde publica el joystick del robot, y que publicara en el tópico de las ruedas. Se programaron los botones que darían las instrucciones de movimiento. En el caso de nuestro grupo, usamos los botones _R2_ y _L2_ para avanzar y retroceder, respectivamente. Además, se configuró la velocidad en línea recta mediante una relación entre los valores de los botones, y la velocidad de giro multiplicando por 10 el valor dado por el joystick.

Como grupo, tuvimos ciertos problemas a la hora de modificar el código, pues al correrlo no sucedía nada. Esto fue lo más difícil del desafío para mí, ya que me costó entender dónde y cómo hacer los cambios necesarios al código. Sin embargo, logramos hacer correctamente la suscripción al joystick. Así, al final se realizó una prueba de manejo que nuestro Duckiebot aprobó con éxito.

Esta capacitación me permitió comprender más los conceptos de ROS que se habían enseñado, principalmente cómo es la creación de un nodo y el proceso de suscripción y publicación de información en tópicos, dado que fue necesario aplicar los conocimientos teóricos sobre esto en el código.
