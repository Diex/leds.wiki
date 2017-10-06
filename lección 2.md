## electronica digital

[enteder el transistor 1](http://www.brighthubengineering.com/diy-electronics-devices/123008-understanding-small-signal-npn-and-pnp-transistors/#imgn_3).  

[la posta](http://www.allaboutcircuits.com/textbook/semiconductors/chpt-4/bipolar-junction-transistors-bjt/).  
[y este también esta super bien](https://learn.sparkfun.com/tutorials/transistors).  

de cualquier forma lo que mas nos interesa es el transistor en corte/saturación:

[explicación absoluta y definitiva](http://www.petervis.com/GCSE_Design_and_Technology_Electronic_Products/Transistor_as_a_Switch/Transistor_as_a_Switch_Biasing.html).  
[ejemplos con LDR](http://www.petervis.com/GCSE_Design_and_Technology_Electronic_Products/Transistor_as_a_Switch/Transistor_as_a_Switch_Using_LDR.html).  


[algunos circuitos de osciladores muy sencillos](http://www.build-electronic-circuits.com/simple-electronic-circuits/).  
[y proyectos electrónicos varios con transistores](http://www.proyectoelectronico.com/simples/intermitente-leds.html).  


[el bc337 un transistor muy usado - 800mA IC !!](http://www.redrok.com/NPN_BC337_45V_800mA_0.625W_Hfe60_TO-92.pdf).  

## mosfets


[los mosfets](https://es.wikipedia.org/wiki/Transistor_de_efecto_de_campo_metal-%C3%B3xido-semiconductor) son una especie de transistores muy particulares. solo ON/OFF y no consumen corriente en la base (que en realidad es un GATE).

[el IRF510 se banca mas de 5A](http://www.radiotechnika.hu/images/IRF510.pdf).  
[este "amplificador" usa mosfets](https://www.dled.com.ar/amplificador-rgb-144w-12vdc-3-canales) por lo que puedo conectar las entradas directamente a los pines de mi arduuno para controlar tira de led de 12 V.


## introducción a arduino


### información general  

+ la placa. [todas sus variantes](https://www.arduino.cc/en/Main/Products)  
+ el lenguaje [referencia online](https://www.arduino.cc/en/Reference/Abs)  
+ la web de arduino [arduino.cc](https://www.arduino.cc/)  
+ el playground [arduino playground](http://playground.arduino.cc/)  
+ todo lo demás (por ejemplo, este curso)

### drivers

[este driver](https://blog.sengotta.net/signed-mac-os-driver-for-winchiphead-ch340-serial-bridge/) funciona en mac el capitan. inlcuso en sierra me funciona.   


### hola mundo  

un "hola mundo" es un pequeño programa que nos sirve para saber si efectivamente tenemos todo correctamente instalado y estamos en condiciones de ponernos a desarrollar nuestros propios proyectos. en este caso, lo mas común es usar el ejemplo "Blink" que viene con el editor.
lo que debería ocurrir luego de cargarlo es que el led montado en la placa del arduino que se encuentra conectado al pin13 titile a intervalos de un segundo.  

Arduino cuenta con una cantidad variable según el modelo de pines que pueden ser usados tanto como entrada como salida. En principio hablamos de los pines digitales, esto es pines que solo pueden manejar dos valores: uno "alto" (HIGH) y uno "bajo" (LOW). 

 
	// setup se va a ejecutar una sola vez cuando arduino inicia
	void setup() {
	  // [pinMode()](https://www.arduino.cc/en/Reference/PinMode) es la función 
	  pinMode(13, OUTPUT);
	}

	// the loop function runs over and over again forever
	void loop() {
	  digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)
	  delay(1000);              // wait for a second
	  digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
	  delay(1000);              // wait for a second
	}


[los pines de salida en arduino](https://www.arduino.cc/en/Tutorial/DigitalPins).   

*Properties of Pins Configured as OUTPUT*

*Pins configured as OUTPUT with pinMode() are said to be in a low-impedance state. This means that they can provide a substantial amount of current to other circuits. Atmega pins can source (provide positive current) or sink (provide negative current) up to 40 mA (milliamps) of current to other devices/circuits. This is enough current to brightly light up an LED (don't forget the series resistor), or run many sensors, for example, but not enough current to run most relays, solenoids, or motors.*

*Short circuits on Arduino pins, or attempting to run high current devices from them, can damage or destroy the output transistors in the pin, or damage the entire Atmega chip. Often this will result in a "dead" pin in the microcontroller but the remaining chip will still function adequately. For this reason it is a good idea to connect OUTPUT pins to other devices with 470Ω or 1k resistors, unless maximum current draw from the pins is required for a particular application.*


## transistores para mover leds de potencia

[el ULN2803 y todos sus parientes](https://www.sparkfun.com/products/312).  
[la hoja de datos](https://www.sparkfun.com/datasheets/IC/uln2803a.pdf).  
[ejemplo usando arduino](http://www.haberocean.com/2014/11/simple-circuit-for-controlling-led-strip-using-arduino-mega-and-uln2803/).  


## Aplicaciones 1: En el ámbito de las artes experimentales.
	
	proyecto: la manifestacion irrepetible de una lejania (v.1.0)
	proyecto: la manifestacion irrepetible de una lejania (v.1.1)
	proyecto: la manifestacion irrepetible de una lejania (v.2.0)	

	leds de potencia
	alimentación.
	consumo.
	calor.
	calculo de instalación y fuentes, cables, interruptores, etc.
	
	[pwm](https://www.youtube.com/watch?v=YmPziPfaByw).  
	[tlc5940](http://www.ti.com/lit/ds/symlink/tlc5940.pdf).  




