## Workshop #3

El problema presentado se centra en la automatización industrial a través de la programación de lógica Ladder para el monitoreo de los niveles de líquido en un tanque químico. El objetivo principal es reducir tanto el consumo de energía como el desperdicio de líquido.

El tanque cuenta con tres sensores (B1, B2 y B3), cada uno representando diferentes estados del nivel del líquido:

* B3: Sensor de sobrellenado (Overflow), indica si el nivel de líquido es demasiado alto.
* B2: Sensor de nivel mínimo, detecta si el nivel de líquido es correcto.
* B1: Sensor de tanque vacío, detecta si el tanque está vacío.

Los distintos niveles de llenado del tanque son:

* Nivel demasiado alto: Riesgo de sobrellenado.
* Nivel correcto: Dentro del rango adecuado.
* Nivel demasiado bajo: Cerca del punto crítico de vacío.
* Tanque vacío: Indica que no hay líquido.

Como se puede ver en la imagen, también se muestra un indicador de error (H5) que se activa cuando hay una discrepancia en las señales, como cuando los sensores no entregan una señal coherente con la situación real del tanque. El sistema busca advertir de un fallo potencial en los sensores.


![image](https://github.com/user-attachments/assets/988d8d7a-89a9-4cf8-a86f-3fa65c2fb374)



