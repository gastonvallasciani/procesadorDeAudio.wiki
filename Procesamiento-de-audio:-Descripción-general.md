## **Procesamiento de Audio**

En la primera parte del desarrollo, el procesado se encuentra orientado a ser utilizado con radios FM. Debido a esto el procesamiento realizado tiene como principal objetivo minimizar perdidas de potencia durante la transmisión. Por lo tanto, se debe tener en cuenta como será modulada la señal transmitida.

LA señal con la que se alimenta el transmisor de FM es la señal mpx. La misma se codifica en el codificador estéreo. El espectro de radiofrecuencia de la señal mpx se divide de la siguiente forma.

* 30Hz a 15kHz: Señal suma.
* 19 kHz: Piloto estéreo
* 23kHz a 53kHz: Señal resta.
* 57kHz: Servicio de datos RDS
* 67kHz a 94kHz: Servicios SCA 

Teniendo en cuenta el contenido frecuencial por encima de 15KHz tienen que ser atenuados los armónicos por encima de dicha frecuencia.  

El procesamiento realizado se subdivide en los siguientes bloques de procesamiento.

1. Filtro pasabajos de 15KHz.
2. 
[https://github.com/gastonvallasciani/procesadorDeAudio/wiki/Simetrizado-de-picos](Simetrizado de picos).
3. Filtro pasabajos 4 KHz.
4. Filtro Pasaaltos de 8KHZ.
5. Filtro Pasabanda de 4 a 8 KHZ.
6. Compresor de bajos.
7. Compresor de medios.
8. Compresor de altos.
9. Limitador de bajos.
10. Limitador de medios.
11. Limitador de bajos.
12. Suma de bandas.

