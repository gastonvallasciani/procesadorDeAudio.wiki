# **¿Que es un poncho?**

Llamamos “Ponchos” a los módulos enchufables que se conectan sobre algún procesador de la familia CIAA. El nombre “Poncho” se utiliza entre la comunidad del proyecto CIAA como sinónimo de “Shield” o placa de expansión.

Estos módulos extienden la funcionalidad de alguna CIAA, EDU-CIAA, picoCIAA, etc., agregando el hardware necesario para distintas aplicaciones.

![](https://raw.githubusercontent.com/ciaa/Ponchos/master/doc/logo_poncho_hd.png)


## **Poncho Procesador de Audio**
El Poncho "Procesador de Audio" es una placa de circuito impreso diseñada para ser montada sobre la EDU-CIAA-NXP. Dicho pcb le brinda a la EDU-CIAA-NXP el hardware necesario para realizar la generación y adquisición de audio. A su vez, implementa protecciones para proteger a la EDU-CIAA-NXP del mal uso del procesador.

Para la generación de audio el poncho posee un DAC PCM5100 para la generación de audio estéreo con un pin de Mute para poder controlar el encendido y apagado de la salida mediante un pin del lpc4337. Además, posee mapeado a la salida el DAC de salida de la EDU-CIAA-NXP para poder realizar desarrollo.

Para la adquisición de audio el poncho posee accesibles los canales 1 y 2 del ADC de la EDU-CIAA-NXP mediante el hardware pertinente para realizar el ajuste de niveles de entrada. Este incluye el agregado de un nivel de continua a la señal de audio adquirida, un ajuste de volumen  y las protecciones pertinentes para la entrada del ADC. Además, se realizará el agregará un ADC por SPI con resolución de 16 bits y 96KHz de frecuencia de muestreo para realizar pruebas de adquisición

Por último, se incluirán 3 leds para usar a modo de indicación de nivel de entrada.

Haciendo [click aquí](https://github.com/gastonvallasciani/CESE-6Co2018_PCB) se accede al repositorio que contiene el poncho desarrollado.

