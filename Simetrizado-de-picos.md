## Simetrizado de picos
## Introducción
Las señales de audio provenientes de la voz humana poseen fuertes asimetrías en sus picos, debido a la forma en que trabaja el conjunto de las cuerdas vocales y las cavidades de resonancia de la boca.

Dicha asmietría reduce la modulación promedio pues un pico positivo del 120% reduce la ganancia de los compresores y hace que los negativos siguientes nunca alcancen el 100% de modulación.

En cambio, si los picos fueran todos iguales en ambas polaridades esto permitiría aumentar la modulación promedio. Esto es lo que hace el simetrizador.

## Implementación
El simetrizado de picos se implementa mediante un compresor de audio cuyo gatillado se realiza mediante el sensado del valor medio de la señal de entrada al compresor.

Haciendo [click aquí](https://drive.google.com/open?id=1PD_-TUNiPDbVD4xO_HVdlnQoWdbCnkxx) se accede a las pruebas realizadas con el simetrizador de picos.