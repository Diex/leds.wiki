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


con mucha maña incluso podes hacer [PWM usando 595](https://www.youtube.com/watch?v=MDmOvbga0uA)   
[post original](http://hackaday.com/2011/07/20/output-up-to-768-pwm-signals-from-one-arduino/)   
[y el upgrade.](http://hackaday.com/2011/07/26/update-arduino-shift-register-pwm-gets-speed-boost/)   
ver ahí la pagina original que ahora no carga...

[la librería para arduino](https://github.com/elcojacobs/ShiftPWM)    

si necesitas armar una matriz solo de 8x8 podés usar el [MAX7219](http://www.instructables.com/id/LED-Matrix-with-Arduino/)   
que se puede usar también para controlar [displays de 7 segmentos](http://www.instructables.com/id/Ejemplo-b%C3%A1sico-con-IC-MAX7219-Matriz-LED-y-visuali/step1/Comprender-el-multiplexado/)   

