**Filtros FIR aplicados a procesamiento de audio**

En acústica, los filtros poseen una frecuencia central de ganancia constante durante una octava o fracción de octava y luego comienzan a atenuar la amplitud con una pendiente que es generalmente de 6 dB/oct, 12 dB/oct o 18 dB/oct.
Al procesar una señal de audio mediante un filtro, se introduce un desplazamiento de fase que puede ser interpretado como un retardo, es decir, que la salida se encuentra retrasada en tiempo con respecto a la entrada. En general, el retardo es diferente para las distintas frecuencias, por lo tanto, cuando se tiene una señal que se encuentra compuesta por muchas frecuencias, a la salida del filtro ésta puede verse afectada en fase, y de esta forma llega desfasada al oyente. 

Los retardos de interés son el retardo de fase y el retardo de grupo. Éstos son una medida de la linealidad de un filtro, lo ideal es que el filtro sea de fase lineal de forma que todas las frecuencias presenten un retardo constante. 

En los procesadores de audio los filtros son utilizados para limitar el ancho de banda de la señal de audio de entrada a 15 kHz. Además, los filtros son utilizados para implementar el filtro _crossover_ de división de bandas y para mejorar la relación señal a ruido a la salida del procesador.

Los filtros FIR (_Finite Impulse Response_, Respuesta Finita al Impulso) poseen la característica de tener una respuesta al impulso de duración limitada en el tiempo y su salida depende únicamente de la señal de entrada. A su vez, tienen la posibilidad de tener fase lineal si su respuesta al impulso es simétrica. El hecho de que la fase sea lineal implica que el filtro no distorsiona la señal en la banda de paso. Ésta es la característica principal para su aplicación para el procesamiento de audio. 

Para este trabajo se implementaron filtros del tipo _Parks Mcclellan_ debido a que este tipo de filtros minimiza el error en la banda de paso y en la banda de _stop_.
