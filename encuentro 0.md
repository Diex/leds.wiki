# conceptos funtamentales: electrotécnia elemental.

## energía eléctrica:

como se distribuye la energía eléctrica y que cuidados que hay que tener para [no electrocutarse.](http://es.wikipedia.org/wiki/Instalaci%C3%B3n_el%C3%A9ctrica). aquí un apunte [mas completo.](http://recursostic.educacion.es/secundaria/edad/4esotecnologia/quincena7/unidad_instalaciones_electricas_indice.html)  

detalles sobre los efectos de la [corriente en el cuerpo humano](https://www.osha.gov/SLTC/etools/construction_sp/electrical_incidents/eleccurrent.html) y las [pautas de seguridad según edenor](http://www.edenor.com.ar/cms/files/SP/riesgoElectrico.pdf) (muy importante). alli se habla de los tiempos de exposición a la corriente eléctrica y sus consecuencias.

## tensión y corriente:

[que es tensión](http://es.wikipedia.org/wiki/Tensi%C3%B3n_(electricidad)) y [que es corriente](http://es.wikipedia.org/wiki/Corriente_el%C3%A9ctrica)  

[la analogía hidraúlica nos permite entender mejor el asunto](http://centrodeartigo.com/articulos-educativos/article_9991.html)  

[ohm](http://es.wikipedia.org/wiki/Georg_Simon_Ohm) y [la ley que lleva su nombre](http://es.wikipedia.org/wiki/Ley_de_Ohm)

[como usar el multímetro/tester](http://es.wikipedia.org/wiki/Mult%C3%ADmetro) como voltímetro y amperímetro.  

vean el tutorial de [afrotech](http://afrotechmods.com/tutorials/2011/11/27/multimeter-tutorial/) que además de medir corriente y voltage, mide continuidad y resistencia. muy importante entender todas las magnitudes y cómo medirlas en la práctica.

## circuitos (o cómo pueden estar las cosas conectadas. 2 formas básicas):  

[circuito serie](http://es.wikipedia.org/wiki/Circuito_en_serie) y [circuito paralelo](http://es.wikipedia.org/wiki/Circuito_en_paralelo) y finalmente, lo mas importante de todo el asunto es como calcular el [consumo en términos de potencia](http://www.areatecnologia.com/electricidad/potencia-electrica.html)  

[aca hay mas formulas para calcular la potencia](http://hyperphysics.phy-astr.gsu.edu/hbasees/electric/elepow.html) (está buenisima esa página. se las super recomiendo para todo)

## formas de alimentar nuestros circuitos y experimentos

[diferencia entre transformador, fuente de alimentación, fuente regulada y las fuentes de tipo "switching"](http://tiposdefuentesdealimentacion.blogspot.com.ar/2011/05/tipos-de-fuentes-de-alimentacion.html):

# semiconductores y leds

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


[calculador de resistencias](http://www.digikey.com/en/resources/conversion-calculators/conversion-calculator-resistor-color-code-4-band)  
[led wizrd](http://led.linear1.org/led.wiz)   

	
# TP 2:
-----


	investigar como se dimmeriza un led. construir un circuito.
	- PWM


## tercera parte:


### problema de la tension en el led: ¿cómo calcular la R si no conozco la Vf del led?

para ello tenemos que utilizar la ley de ohm.

[ley de ohm](http://www.neoteo.com/electronica-basica-ley-de-ohm-resistencias/)   
[tensión y corriente](http://www.neoteo.com/tension-corriente-led-resistencias/)   
[cómo medir la tensión característica Vf](http://www.inventable.eu/2010/08/24/como-medir-la-tension-caracteristica-de-un-led/)   
[mucha data al respecto](http://www.thebox.myzen.co.uk/Tutorial/LEDs.html)   


## introducción a arduino


### información general  
+ la placa. [todas sus variantes](https://www.arduino.cc/en/Main/Products)  
+ el lenguaje [referencia online](https://www.arduino.cc/en/Reference/Abs)  
+ la web de arduino [arduino.cc](https://www.arduino.cc/)  
+ el playground [arduino playground](http://playground.arduino.cc/)  
+ todo lo demás (por ejemplo, este curso)

# hola mundo  

un "hola mundo" es un pequeño programa que nos sirve para saber si efectivamente tenemos todo correctamente instalado y estamos en condiciones de ponernos a desarrollar nuestros propios proyectos. en este caso, lo mas común es usar el ejemplo "Blink" que viene con el editor.
lo que debería ocurrir luego de cargarlo es que el led montado en la placa del arduino que se encuentra conectado al pin13 titile a intervalos de un segundo.  el código (copio este aca pero en general debería buscar los ejemplos en la [raiz de este repositorio](https://github.com/Diex/arduinodesdecero/))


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




