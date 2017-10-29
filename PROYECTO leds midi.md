el proyecto que les mostré el otro día estaba compuesto de estas partes:

ableton live produce una secuencia midi conocida (todas notas iguales C4 para encender el/los leds y el velocity controla la intensidad).  

la data midi sale de mi compu a traves de una interfase usb->midi [como esta](https://articulo.mercadolibre.com.ar/MLA-632657493-interfaz-cable-midi-usb-teclados-pianos-bateria-pc-mac-_JM).  yo estaba usando una maudio que ya no se fabrica mas. [parecida a esta](https://www.amazon.com/M-Audio-MIDISPORT-2x2-Anniversary-Interface/dp/B001D5D454). cualquier interfase usb->midi sirve. si podés verla en tu SO como un dispositivo midi estas ok.   

la data midi que sale de la interfase la capturo en un arduino mega usando [este circuito de entrada](http://libremusicproduction.com/tutorials/arduino-and-midi-in) que usa un [optoacoplador](https://es.wikipedia.org/wiki/Optoacoplador) para separar electricamente la pc del arduino.   

el circuito de entrada midi esta conectado a los [pines del USART1](https://www.arduino.cc/en/Hacking/PinMapping2560) en el atmega. en este caso el pin 45 (RX1).  

la data midi la proceso utilizando la librería [Arduino Midi Library](https://github.com/FortySevenEffects/arduino_midi_library/) disponible en el library manager de arduino.   

el código parsea el evento midi. solo captura los mensajes de nota (noteOn, noteOff) y si el valor de nota coincide, enciende o apaga el led con la intensidad del velocity (el segundo parámetro en el mensaje midi)
[el código es este.](https://github.com/Diex/leds/blob/master/cceba/ejemplo_MIDI_pwm/ejemplo_MIDI_pwm.ino).   

y para conectar cualquier tipo de led y carga uso un circuito basado en mosfets. [aca](http://joost.damad.be/2012/09/dimming-12v-led-strip-with-mosfet-and.html) explican la técnica con lujo de detalles. el circuito básico [es este](http://1.bp.blogspot.com/-I0g7AYUF-Pg/UF7_hfQ0EGI/AAAAAAAADl0/9YHocMwGPAY/s1600/basic_pwm.png). 
  
