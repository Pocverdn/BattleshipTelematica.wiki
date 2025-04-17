Nuestro protocolo tiene como objetivo ser optimo cuando viene a la a cantidad de información mandadava a estar específicamente diseñado para trabajar con no solo con partidas de batalla naval, pero va a estar optimizado para las características de como se nos pedio hacer el juego específicamente. El código tiene instrucciones de como se deben cambiar las funciones para adaptar el protocolo para otras especificaciones y tiene funciones alternativas que funcionan para estas.
  
# Vocabulario
El vocabulario es simple.
Consiste en binarios de las siguientes estructuras:

## Mapa de estructuras:
![image](https://github.com/user-attachments/assets/8fdf5b0c-489d-455b-9dd7-c260a131224f)
# Codificación (protocolo):
Codificamos los archivos antes de mandarlos.
Como no vamos a usar todo el tamaño del char vamos a usar la cantidad mínima de bits que requerimos, 1 para la dirección, 4 para cada componente ubicación (por que solo va hasta 10) y 3 para el tamaño (Por que solo va hasta 5).
Aca hay un ejemplo:
![image](https://github.com/user-attachments/assets/f5b6a516-f004-4314-9a0c-c874e45ea060)
