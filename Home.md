Objetivos

- Explicación de el funcionamiento de un led
- Circuitos eléctricos realizados en clase
- Programas realizados en clase

Método Experimental

¿Como funciona un led?
Un led se define como un diodo el cual permite el paso de la corriente en un solo sentido. Cuando la corriente pasa a través de él se dice que el diodo se encuentra polarizado directamente y es en ese momento que comienza a emitir luz. El led se compone de un cátodo y un ánodo, que son dos conectores que permiten la conexión con la corriente eléctrica, en su interior se encuentran la copa reflectora, el semiconductor, el hilo conductor y la capsula plástica. Al conectar el diodo en polarización directa la corriente pasa por el semiconductor por medio del cátodo y el ánodo, es este elemento el que emite la luz. Cabe destacar que para esto el ánodo (la patilla de conexión más larga) se debe conectar al positivo y el cátodo (la patilla de conexión más corta) al negativo. Es de fundamental importancia que las patillas esten bien conectadas ya que de los contrario el paso de la corriente no podra efectuarse y el led no emitirá luz.
Otro aspecto importante en el circuito planteado en clases es la incorporación de una resistencia electrica. Esta se define como la oposición al paso de la corriente, y particularmente en la experiencia se utilizaron dos tipos de resistencias, una resistencia lineal fija y una resistencia variable (potenciometro).
La potencia de trabajo de un led se encuentra entre los 1.7 y 3.3 Voltios. 


El primer circuito realizado en la experiencia es el siguiente:

![](https://github.com/fernandomillacaris/fernando.millacaris/blob/master/circuitoblink.png)

El codigo de programacion de este circuito es el siguiente:
https://github.com/fernandomillacaris/fernando.millacaris/blob/master/programablink
El cual consiste básicamente es prender las luces de los led en orden, uno a la vez, para lo cual el Arduino manda la señal de encender el pin 13 en 1000 milisegundos y luego apagar este pin en otros 1000 milisegundos. Es el mismo procedimiento para el pin 12 y 11.

El segundo circuito realizado en la experiencia es el siguiente:
![](https://github.com/fernandomillacaris/fernando.millacaris/blob/master/circuitofor.png)

El codigo de programacion de este circuito es el siguiente:
https://github.com/fernandomillacaris/fernando.millacaris/blob/master/CicloFor
Este código consiste en la utilización de un ciclo For, el cual se realiza gracias a la función "loop" que integra un contador "i". Este contador va multiplicado al tiempo de encendido y apagado para que cuando el contador aumente, también lo lo haga el tiempo de prendido y apagado. 

Conclusión

Esta primera actividad familiariza al alumnado con los dispositivos Arduinos, se realizaron múltiples circuitos y códigos para observar sus diferentes aplicaciones, ademas de observar el funcionamiento de un potenciómetro el cual aumentaba la intensidad de la luz producida por un led. 
Con respecto a las resistencias utilizadas se afirma que son fundamentales en cualquier circuito electrico ya que el voltaje es inversamente proporcional a la resistencia electrica y directamente proporcional a la intensidad de corriente, esto quiere decir que la resistencia electrica evita que un circuito electrico provoqué un corto circuito o que queme algun componente, como por ejemplo en la experiencia que el alumnado quemo uno de los led utilizados.
Con respecto al Arduino se identifico sus entradas y salidas, su botón "reset" y ademas del hecho de que cada vez que se realiza un circuito este debe tener una conexión al positivo de la placa de modulo de potencia (en este caso se energizó con 5V), y una conexión al negativo de la placa (en este caso el pin GND). 
