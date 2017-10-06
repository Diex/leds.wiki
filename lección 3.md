# resumen de las lecciones anteriores

[formas de manejar leds](http://www.pcbheaven.com/userpages/LED_driving_and_controlling_methods/)   

# matrices de leds

cuando queremos controlar una gran cantidad de leds, es evidente que el total de pines de salida de cualquier dispositivo digital es limitado para cosas de escala incluso pequeña.
rápidamente podemos agotar los pines de salida si queremos tener control independiente sobre leds individuales o grupos de leds.
para poder controlar mas cantidad de leds hay que expandir las salidas, en este caso del arduino.

[para ello se usa la técnica de multiplexado](http://panamahitek.com/el-multiplexado-de-leds-con-arduino/)   

una pantalla por ejemplo usa multiplexado a alta velocidad. aprovechando la persistencia de la visión, la imagen total se integra en el cerebro a pesar de que nunca están todos los leds encendidos al mismo tiempo.

[un ejemplo simple](http://www.microcontroladorespic.com/tutoriales/Multiplexado/displays.html)   
[mas complejo usando tri-states](http://electrocirc.blogspot.com.ar/2012/05/tecnica-charlieplexing-para-controlar.html)   

## circuitos integrados para multiplexar

[el 74HC595 pone de manera paralela los bits que recibe de forma serial](https://www.sparkfun.com/products/13699)   
[arduino tiene la función shiftOut justamente para esto](https://www.arduino.cc/en/Tutorial/ShiftOut)   


