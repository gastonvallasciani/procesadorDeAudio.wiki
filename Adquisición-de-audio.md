# **Adquisición de audio**
## **Implementación**
La adquisición del canal derecho e izquierdo de audio se realiza mediante los canales 1 y 2 del ADC del LPC4337 respectivamente. La misma se realiza a una frecuencia de conversión de 44 KHz y posee una resolución de 10 bits. El firmware de adquisición se implementó con hardware proxy patterns aplicados en lenguaje C en sistemas embebidos para abstraer el módulo de adquisición de audio del programa principal. De esta forma, si se desea cambiar el método de adquisición a futuro solo habrá que modificar el driver implementado con hardware proxy patterns. A continuación se describe la técnica de abstracción de hardware utilizada.
## **Hardware Proxy Patterns**
