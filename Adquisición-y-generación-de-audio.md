# **Adquisición y generación de audio**
## **Digitalización de una señal de audio**
El equipo desarrollado en este trabajo implementa distintos filtros y comprime señales de audio. La señal de audio es una señal sonora capturada por un transductor de presión que convierte ondas sonoras en señales analógicas. 

Las principales características de este tipo de señales en el dominio temporal son: valor pico, rango dinámico, potencia y  relación señal a ruido. El rango dinámico indica la relación entre la amplitud máxima de la señal y la amplitud mínima por encima del nivel de ruido. La relación señal a ruido es el cociente entre la potencia de la señal y la potencia de ruido.
En el dominio de la frecuencia caracterizan a este tipo de señales el ancho de banda, la frecuencia fundamental y la distorsión armónica. Una señal de audio posee un ancho de banda que se encuentra comprendido en el rango audible de frecuencias de 20 a 20 kHz.

Los principales parámetros para la digitalización de una señal de audio analógica son la frecuencia de muestreo y la resolución. Los valores usuales para estos dos parámetros son para la frecuencia de muestreo 44,1 kHz en adelante, mientras que la resolución toma valores de 8 bits, 10 bits, 16 bits o 24 bits para audio de alta calidad.

Cuando se digitaliza una señal analógica se debe tomar en cuenta el teorema de Nyquist. Este teorema especifica que para digitalizar una señal analógica y posteriormente poder reconstruirla como la señal original se debe muestrear como mínimo con una frecuencia del doble de la frecuencia máxima de la señal que se quiere digitalizar. Si se tiene en cuenta que la señal de audio posee un ancho de banda de 20 kHz, la frecuencia de muestreo mínima debe ser de 44 kHz. 

En todo sonido complejo, como el que produce un instrumento de cuerda, las frecuencias que se generan pueden ser superiores a 20 kHz. Cuando se digitaliza un sonido que contiene frecuencias superiores a las que puede codificar el uC, se produce el fenómeno llamado _aliasing_. Este fenómeno introduce frecuencias nuevas que no estaban presentes en la señal original lo que aumenta la distorsión. 

Otro problema inherente al sistema de digitalización se produce cuando la amplitud de una muestra no se ajusta a un valor múltiplo de 6 dB. En ese caso, el bit que ocupa se resuelve por proximidad, con lo que se introducen constantes redondeos que añaden distorsión. Esta distorsión es especialmente audible y degrada la calidad del sonido de manera muy notoria. A este problema se lo denomina error de cuantización.  Este tipo de error no se produce únicamente durante la digitalización sino que también se produce en cualquier operación que se realice sobre una señal de audio digital.

## **Hardware Proxy Patterns**
Un patrón, en ingeniería de software, es una solución general reutilizable que es aplicable a un problema que ocurre comúnmente durante la etapa de diseño del software. Un patrón no se puede transformar directamente en código, sino que es una descripción o plantilla sobre cómo se puede resolver un problema, el cual puede aplicarse en diferentes situaciones. Los patrones son una formalización de buenas prácticas de diseño de software.
Los patrones permiten abstraer la implementación de software, lo que permite generar código reutilizable. Si bien son técnicas de programación aplicadas a software existen clases de patrones para sistemas
embebidos. \cite{patterns}

En este trabajo se implementó un patrón de diseño de hardware. La función de este patrón es crear un elemento de software responsable de acceder a un elemento de hardware y encapsular la implementación de códigos y datos del mismo.
El patrón utiliza una clase para encapsular todos los accesos al dispositivo de hardware, independientemente de su interfaz física. El patrón publica servicios que permiten escribir y leer valores desde y hacia el equipo, así como inicializar, configurar y cerrar el mismo. Además, el patrón provee una interfaz independiente
de la  interfaz  específica  del  hardware,  lo cual promueve una  fácil modificación en caso de que el equipo o su implementación cambie.
