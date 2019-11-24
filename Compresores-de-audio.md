**Compresores de audio**

Los compresores de audio son utilizados para modificar el rango dinámico de la
señal de audio. En este trabajo se implementó un compresor digital tipo VCA (_Voltage Controlled Amplifier_, Amplificador Controlado por Voltaje) basado en detección de picos. 

El compresor se compone principalmente de un detector de nivel, un control de
ganancia y un amplificador controlado por voltaje. Su funcionamiento consiste en comparar periódicamente la señal de entrada con un valor de tensión determinado, al cual se lo denomina umbral; mientras este valor no es superado, el compresor no actúa, es decir, la ganancia del VCA siempre es igual a la unidad.
Caso contrario, cuando el valor de entrada supera el valor umbral el VCA actúa y comprime la señal según la relación de compresión del compresor.

El compresor tiene los siguientes parámetros configurables:

* Umbral: como fue explicado anteriormente es el valor de tensión a partir del cual actúa el compresor. Esta acción se denomina “gatillado”.
* Relación de compresión: es una medida de cuánto comprime el compresor.	
* Tiempo de ataque: es el tiempo que tarda en comprimir hasta el máximo valor de salida fijado por la relación de compresión luego del gatillado.
* Tiempo de relajación: es el tiempo de vuelta al estado de reposo del compresor luego de finalizado el tiempo de ataque.
	

Los distintos parámetros temporales permiten incorporar los cambios graduales de la ganancia. ésto se logra a través de una envolvente que tarda un determinado tiempo en actuar hasta lograr la compresión fijada por la relación de compresión.
En la figura \ref{fig:compresorTimes} se observa como el procesador opera de manera gradual hasta lograr el control cuando se ingresa una señal continua con una amplitud mayor al umbral. Igualmente sucede al retirar la compresión, se produce una descompresión suave y controlada. \cite{comp}
