# Bitácora capacitación 6

En la sexta capacitación, se presentó el concepto de autonomía, enseñando los distintos niveles y tipos que existen. A partir de esto, el desafío consistió en implementar un sistema de autonomía paralela de nivel 3. El objetivo de esto es hacer que el Duckiebot frene al reconocer a un pato, para que no lo atropelle.

Lo primero que hicimos luego de encender el Duckiebot, fue crear una copia del archivo joy_challenge.py, para poder crear un nodo que tuviera la instrucción del frenado a partir de la modificación de ese mismo código. Este nodo se suscribía a las instrucciones del mando y a la distancia del objeto (pato) y publicaba en las ruedas del robot.

Las instrucciones que le dimos fueron que, cuando el pato se encontrase menor a cierta distancia (en nuestro caso 250 mm), el Duckiebot debía dejar de avanzar, pero sí podía retroceder y girar, para así poder evitar la tragedia.

Lamentablemente, después de muchos intentos y distintas modificaciones, no logramos que el robot frenara al reconocer al pato. Incluso, en una ocasión el joystick no hacía nada. No logramos identificar nunca el error en el código. Probablemente había una equivocación a la hora de publicar en las ruedas. En este sentido, no logramos cumplir con el desafío. 

De todas formas, logramos aprender lo que era la autonomía en un robot, y en la próxima capacitación continuaremos con el desafío.