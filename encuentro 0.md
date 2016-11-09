#  ENCUENTRO 0
-------------- 

## primera parte  

## Conceptos funtamentales: Electrónica básica aplicada

# energía eléctrica:

como se distribuye la energía eléctrica y que cuidados que hay que tener para [no electrocutarse.](http://es.wikipedia.org/wiki/Instalaci%C3%B3n_el%C3%A9ctrica). aquí un apunte [mas completo.](http://recursostic.educacion.es/secundaria/edad/4esotecnologia/quincena7/unidad_instalaciones_electricas_indice.html)  

efectos de la [corriente en el cuerpo humano.](https://www.osha.gov/SLTC/etools/construction_sp/electrical_incidents/eleccurrent.html)  
y las [pautas de seguridad según edenor](http://www.edenor.com.ar/cms/files/SP/riesgoElectrico.pdf) (muy importante). alli se habla de los tiempos de exposición a la corriente eléctrica y sus consecuencias.


## tensión y corriente:

[que es tensión](http://es.wikipedia.org/wiki/Tensi%C3%B3n_(electricidad)) y 
[que es corriente](http://es.wikipedia.org/wiki/Corriente_el%C3%A9ctrica)

[la analogía hidraúlica nos permite entender mejor el asunto](http://centrodeartigo.com/articulos-educativos/article_9991.html)  

[como usar el multímetro/tester](http://es.wikipedia.org/wiki/Mult%C3%ADmetro) como voltímetro y amperímetro.  

vean el tutorial de [afrotech](http://afrotechmods.com/tutorials/2011/11/27/multimeter-tutorial/) que además de medir corriente y voltage, mide continuidad y resistencia. muy importante entender todas las magnitudes y cómo medirlas en la práctica.

## circuitos básicos:  

[circuito serie](http://es.wikipedia.org/wiki/Circuito_en_serie) y [circuito paralelo](http://es.wikipedia.org/wiki/Circuito_en_paralelo)  

[ohm](http://es.wikipedia.org/wiki/Georg_Simon_Ohm) y [la ley que lleva su nombre](http://es.wikipedia.org/wiki/Ley_de_Ohm)

y finalmente, lo mas importante de todo el asunto es como calcular el [consumo en términos de potencia](http://www.areatecnologia.com/electricidad/potencia-electrica.html)  

[aca hay mas formulas para calcular la potencia](http://hyperphysics.phy-astr.gsu.edu/hbasees/electric/elepow.html) (está buenisima esa página. se las super recomiendo para todo)



# TP1:
------

buscar en internet el circuito, comprar los componentes y armar un circuito de destello de led

	- oscilador (con NE555)
	- semiconductores
	- CI
	- pov 
		PROYECTO: la molecula del mes
	- mcu


## segunda parte  

## formas de alimentar nuestros circuitos y experimentos
[diferencia entre transformador, fuente de alimentación, fuente regulada y las fuentes de tipo "switching"](http://tiposdefuentesdealimentacion.blogspot.com.ar/2011/05/tipos-de-fuentes-de-alimentacion.html):


[un site con toneladas de información en castellano](http://www.ledfacil.com.ar)  

+ ¿que es un led?
	
	principio semiconductor
	el diodo
	transistor
	invencion del led
	circuitos integrados
	microcontroladores

+ caracteristicas de los leds
	
	tension y corriente en el led
	calculo de corrientes en circuitos con led
	curva de tensiones/intensidad luminica en el led
	curva de corrientes/color en el led

+ los tipos y sus aplicaciones

	circuitos básicos y cálculos necesarios para su aplicación instantánea. (led wizard)



	
# TP 2:
-----

	investigar como se dimmeriza un led. construir un circuito.
	- PWM


## tercera parte:


### problema de la tension en el led: ¿cómo calcular la R si no conozco la Vf del led¿

		http://www.neoteo.com/electronica-basica-ley-de-ohm-resistencias/
		http://www.neoteo.com/tension-corriente-led-resistencias/

		http://www.inventable.eu/2010/08/24/como-medir-la-tension-caracteristica-de-un-led/
		http://forum.arduino.cc/index.php?topic=106994.0
		http://www.thebox.myzen.co.uk/Tutorial/LEDs.html


	respuesta TP2

	revisar los circuitos del tp 1
	construir un dimmer con 555

		- dimmer
		- pwm


+ introducción a arduino

+ transistores para mover leds de potencia

+ Aplicaciones 1: En el ámbito de las artes experimentales.
	
	proyecto: la manifestacion irrepetible de una lejania (v.1.0)
	proyecto: la manifestacion irrepetible de una lejania (v.1.1)
	proyecto: la manifestacion irrepetible de una lejania (v.2.0)	

	leds de potencia
	alimentación.
	consumo.
	calor.
	calculo de instalación y fuentes, cables, interruptores, etc.




CLASE 4:
	repaso de lo visto hasta el momento:
		- tatiana:
			estaría bueno saber un poco más de la parte práctica, cómo soldar, armar los circuitos y esas cosas
			una cosa más ¿llegaremos a ver algunas cuestiones de iluminación de obra?
		
		- gustavo: 			
			en algún momento hablaste de hacer el circuito en placas de cobre; pero también mostraste uno hecho por vos sobre una placa de cartón prensado con agujeritos.
			¿cuándo se recurre a uno u otro? 
			¿dónde se consiguen?

		- claudio:
			Quiero aprender a hacer un circuito que maneje una matriz de leds (o un cubo, que es lo mismo pero con una dimensión mas) donde se pueda programar el encendido/apagado y brillo de cada uno en forma independiente. 
			Seamos claros, quiero hacerme el cartel de Coca Cola q está en la 9 de Julio. 
			Vengo haciendo placas y pruebas en protoborad usando el tlc 5940 combinado con el 74hc595 y aun no he podido hacerlos funcionar. 
			La última placa solo usa dos 74hc595 controlada por un arduino para manejar una fila de 16 leds pero no funciona tampoco y la estoy revisando, aunque el problema tb puede ser la conexión de la PC al arduino. 
			Tengo hecha tb una placa que utiliza un 74hc595 un Pic 16F628A y una memoria eeprom pero aun no se cargar el programa en el pic pues hace poquito me compré el grabador PIC por lo tanto aun no pude probar la placa. Te cuento todo esto para que maso te des una idea de donde estoy.
			yo aprovecharía el tiempo al maximo para ver si podemos entrar en el tema del control de arrays de leds y arduino. 

		- Alejandra:
			Le quería preguntar cuáles son los elementos básicos que tengo que tener para armar el led dimerizado cómo el que hicimos la clase anterior.
			Sería interesante también que nos dé alguna información respecto de los beneficios de cambiar la iluminación de nuestras viviendas que están iluminadas mayormente con lámparas de bajo consumo a iluminación con luces de led.

		- laura:
			Hola Diego. lo que quiero hacer para mi proyecto de grado es conectar seis halogenas en serie con led piraña. 
			también me gustaría hacer un tablero de leds.


	proyecto: bytebeat


CLASE 5:



	leds y dmx

	processing:
	http://processing.org/exhibition/

	arduino:
	http://blog.arduino.cc/
	http://arduino.cc/es/

	proveedor de arduino local:
	http://www.ditentec.com.ar/

	proveedor de arduino usa:
	http://www.adafruit.com/index.php?main_page=adasearch&q=arduino+uno

	arduino y dmx:
	http://playground.arduino.cc/Learning/DMX
	
	librería dmx para arduino: 
	http://code.google.com/p/tinkerit/downloads/detail?name=DmxSimple_v2.zip&can=2&q=

	conversor arduino/dmx:
	http://fritzing.org/projects/arduino-to-dmx-converter/
	http://playground.arduino.cc//DMX/DMXShield

	software para diseñar en protoboard:
	http://fritzing.org/

	protocolo osc:
	http://opensoundcontrol.org/

	como convertir de binario a decimal:
	http://www.exploringbinary.com/binary-converter/
	
	http://www.madmapper.com/controlling-led-strips-from-madmapper/




	http://www.pcbheaven.com/userpages/LED_driving_and_controlling_methods/
	http://makezine.com/projects/charlieplexing-leds-with-an-avr-atmega328-or-arduino/
	formas de drivear un led: http://www.instructables.com/id/Circuits-for-using-High-Power-LED-s/?ALLSTEPS


leer y entender estos tutorial:
http://www.elcojacobs.com/using-shiftpwm-to-control-rgb-leds-with-arduino/
http://www.instructables.com/id/PixelBrite/



Aplicaciones 3: Iluminación controlada por ordenador

cicuitos de control de leds por DMX.

proyectos: 
interfase pc a DMX utilizando 1 arduino y 3 componentes extra
patch en PD para controlar nuestra interfase DMX
control de algún sistema profesional vía DMX.


http://ledfacil.com.ar/
http://wordsmith.org/anagram/
http://www.afrotechmods.com/
https://www.facebook.com/groups/tecnoxescena/
http://home.cogeco.ca/~rpaisley4/LM555.html
http://www.ti.com/lit/ds/symlink/ne555.pdf
https://www.circuitlab.com/

http://olaconmuchospeces.com.ar/archives/683

