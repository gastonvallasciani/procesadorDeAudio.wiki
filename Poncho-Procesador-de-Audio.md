# **¿Que es un poncho?**

Llamamos “Ponchos” a los módulos enchufables que se conectan sobre algún procesador de la familia CIAA. El nombre “Poncho” se utiliza entre la comunidad del proyecto CIAA como sinónimo de “Shield” o placa de expansión.

Estos módulos extienden la funcionalidad de alguna CIAA, EDU-CIAA, picoCIAA, etc., agregando el hardware necesario para distintas aplicaciones.

![](https://raw.githubusercontent.com/ciaa/Ponchos/master/doc/logo_poncho_hd.png)


## **Poncho Procesador de Audio**
El Poncho "Procesador de Audio" es una placa de circuito impreso diseñada para ser montada sobre la EDU-CIAA-NXP. El poncho le brinda a la EDU-CIAA-NXP el hardware necesario para realizar la generación y adquisición de audio. 

El poncho se puede subdividir en dos grandes bloques. El primero para la adquisición y la generación de audio mono estéreo y el segundo para la adquisición y generación de audio estéreo. 

El primer bloque utiliza un ADC 3 del LPC4337 para adquisición de la señal de audio previamente procesada por un mezclador de audio que suma canal izquierdo, canal derecho y una señal de continua, y genera la señal de audio mono estéreo mediante el DAC interno del LPC4337. 

El segundo bloque utiliza los ADC 2 y 3 para adquirir independientemente las señales canal derecho y canal izquierdo a través de 2 mezcladores que les suman un nivel de continua a cada una y realiza la generación de audio estéreo mediante un DAC PCM5100 con un pin de Mute para poder controlar el encendido y apagado de la salida mediante un pin del lpc4337.

En los dos bloques la etapa mezcladora posee un control de volumen para ajustar el nivel de la señal de entrada. Para proteger al microcontrolador se utilizan los jumpers J8, J5 y J4 para poder descaoplar ambas partes del circuito durante la puesta en marcha de la placa.

El poncho posee 3 leds de propósito general para generar indicaciones al operador del equipo.

A continuación se presenta una imagen del poncho montado sobre la EDU-CIAA NXP.

![Poncho procesador de audio para EDU-CIAA NXP](https://drive.google.com/drive/folders/1KED4owrWe_qpSOkn-bTgKteu2Vx0XHTY)

Haciendo [click aquí](https://github.com/gastonvallasciani/CESE-6Co2018_PCB) se accede al repositorio que contiene el poncho desarrollado.

