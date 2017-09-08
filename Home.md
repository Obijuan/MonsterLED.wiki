# MonsterLED

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/MonsterLED-01.jpg)

Controlador VGA simple para **FPGAs Libres**. Convierte tu **pantalla VGA** en un **LED gigante** :-)

En esta **animación** se puede ver el **MonsterLED** en acción. La **salida digital de 1 bit** de un **sensor de infrarrojos** se muestra por la pantalla. Cuando se acerca el papel, el sensor devuelve **0** y la pantalla se pone **negra**. Cuando detecta un objeto devuelve **1** y la pantalla se pone **roja**

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/MonsterLED-02.gif)

## Contenido

* [Materiales necesarios](https://github.com/Obijuan/MonsterLED/wiki#materiales-necesarios)
* [Conexión de la FPGA a la VGA](https://github.com/Obijuan/MonsterLED/wiki#conexi%C3%B3n-de-la-fpga-a-la-vga)
  * [Conexión con cables hembra-hembra](https://github.com/Obijuan/MonsterLED/wiki#conexi%C3%B3n-con-cables-hembra-hembra)
  * [Conexión a través de placa entrenadora](https://github.com/Obijuan/MonsterLED/wiki#conexi%C3%B3n-a-trav%C3%A9s-de-placa-de-entrenamiento-breadboard)
  * [Conexión con PCB propio](https://github.com/Obijuan/MonsterLED/wiki#conexi%C3%B3n-con-pcb-propio)
* [Probando el MonsterLED](https://github.com/Obijuan/MonsterLED/wiki#probando-el-monsterled)
* [Créditos](https://github.com/Obijuan/MonsterLED/wiki#creditos)
* [Autor](https://github.com/Obijuan/MonsterLED/wiki#autor)
* [Licencia](https://github.com/Obijuan/MonsterLED/wiki#licencia)

## Materiales necesarios

* 1 [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki) board o placa con FPGA libre compatible
* 3 Resistencias de 270 ohm (de 1/4 W)
* 1 Conector hembra VGA para circuito impreso (opcional)
* 1 pantalla VGA

## Conexión de la FPGA a la VGA

Los **monitores VGA** tienen de salida un **conector macho de 15 pines**, agrupados en 3 filas de 5

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga_connector-02.jpg)

De todos ellos, sólo nos interesan **6**:

* **R**,**G**,**B** : (Red, Green, Blue) Son los 3 pines por donde entra una señal analógica de 75ohm y 0.7v, que representa los 3 colores: rojo, verde y azul.
* **HS**: Señal digital de sincronismo horizontal (Horizontal Sync)
* **VS**: Señal digital de sincronismo vertical (Vertical Sync)
* **GND**: Masa

Esta es la disposición en el **conector VGA**:

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga_connector-01.png)

La conexión con la FPGA se hace a través de los pines de **3.3v**, que en la tarjeta **Icezum Alhambra** son los pines del **conector amarillo** (denotados por **GPx** en Icestudio)

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-FPGA-conexion-02.png)

El **esquema de conexionado** es el siguiente:

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-FPGA-conexion.png)

La **conexión entre la VGA y la FPGA** la podemos **materializar** de diferentes maneras. Aquí muestro tres formas de hacerlo:

* Conexión con cables hembra - hembra
* Conexión con cables macho - hembra y placa entrenadora
* Conexión con PCB propio

### Conexión con cables hembra-hembra

Esta es la manera más **rápida y sencilla** de hacer nuestra conexión. Material necesario:

* **3 Resistencias** de 270 ohmnios y 1/4W de potencia
* **9 cables** hembra - hembra

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-FPGA-conexion-03.png)

Y esta es la **conexión física**. Se pueden utilizar cables de cualquier color, pero en este conexionado, para mostrarlo con más claridad, he usado diferentes colores. Las líneas **RGB** van los colores que representan: **Rojo**, **verde** y **Azul**. El **amarillo** y el **gris** son para **VS** y **HS**, y el **negro** para **GND**.

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-FPGA-conexion-04.jpg)

Al ser cables **hembra**, se pueden **enchufar directamente** a los **pines macho** del conector **VGA** del monitor, sin tener que hacer ninguna soldadura. Sólo hay que conectar uno de los pines de masa (**GND**), ya que están conectados internamente. Yo he elegido el **pin** 5 de la VGA

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-FPGA-conexion-05.jpg)

Los cables de las señales RGB, llevan la **resistencia de 270 ohmnios** en serie. Acortamos las pata de las resistencias y las introducirlas por las hembras de los cables, sin necesidad de soldar

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-FPGA-conexion-06.jpg)

Y por el otro extremo se conectan a los pines machos del **conector amarillo** de la **Icezum Alhambra**.  Los cables **HS** y **VS** se conectan directamente, sin resistencia. El cable de GND se conecta a cualquier pin negro de la placa

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-FPGA-conexion-07.jpg)

### conexión a través de placa de entrenamiento (Breadboard)

Otra forma de conectar la VGA a la FPGA es mediante una **placa de entrenamiento**, donde se colocan las resistencias. Los materiales que se necesitan son:

* 3 resistencias de 270 ohmnios y 1/4W
* 3 cables hembra-hembra
* 6 cables macho-hembra
* 1 placa de entrenamiento

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-FPGA-conexion-08.png)

El circuito es igual al anterior, pero ahora se usa la **placa de entrenamiento** para colcar las resistencias. Los cables tres cables hembra-hembra se usan para la conexión de las señales de **GND**, **HS** y **VS**. Los cables macho - hembra se corresponden con las señales **R**, **G** y **B**, y van desde el conector VGA hasta la placa de entrenamiento (macho).  Se conectan con la resistencia, y por el otro extremo sale otro cable macho-hembra hacia el conector amarillo de la Icezum Alhambra.

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-FPGA-conexion-09.jpg)


### Conexión con PCB propio

Las dos opciones anteriores son muy sencillas y están bien para hacer pruebas rápidas, sin embargo, para poder probar diferentes monitores, o para hacer demos en las charlas/talleres es más práctico **soldar una placa propia**

Los **componentes necesarios** son:

* Conector hembra de VGA para circuito impreso
* 3 resistencias de 270 ohmios y 1/4W
* Un cable hembra-hembra (para la conexión de GND)
* Un cable de bus
* Una placa para soldadura de prototipos

Cada uno se puede hacer la placa a su manera. El **prototipo** que yo he creado es este

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-FPGA-conexion-10.png)

Y esta es la **conexión a la FPGA**. Se utiliza un **cable de bus** que se pincha en los conectores macho de la placa por un lado, y en el conector amarillo de la Izum Alhambra. Hay que colocar un **cable hembra-hembra** adicional para la conexión de **GND**

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-FPGA-conexion-11.jpg)

## Probando el MonsterLED

Para probar el monsterLED sigue los **siguientes pasos**:

1. **Conecta la Icezum Alhambra** a la pantalla VGA, como se ha indicado en el apartado anterior

2. **Baja este circuito de ejemplo**: [03-VGALED-red-Parpadeo.ice](https://github.com/Obijuan/MonsterLED/raw/master/vga_collection/examples/01-VGA-LED-Tests/03-VGALED-red-Parpadeo.ice)

3. **Ábrelo en Icestudio**

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-LED-01.png)

4. **Cárgalo** en la Icezum Alhambra

5. **La pantalla empezará a parpadear** (rojo-negro) a una velocidad de 1 vez por segundo

![](https://github.com/Obijuan/MonsterLED/raw/master/wiki/vga-LED-02.gif)


## Creditos

* He basado este trabajo en la información disponible en este enlace [Pong project](http://www.fpga4fun.com/PongGame.html) de **FPGA4fun**. ¡Muchas gracias!

## Autor

* [Juan González Gómez](https://github.com/Obijuan) (Obijuan)

## Licencia

![](https://github.com/Obijuan/myslides/raw/master/wiki/attribution-share-alike-creative-commons-license.png)  
[Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

