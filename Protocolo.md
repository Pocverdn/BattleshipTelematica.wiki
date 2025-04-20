Nuestro protocolo tiene como objetivo ser optimo cuando viene a la a cantidad de información mandada. Va a estar diseñado para trabajar no solo con partidas de batalla naval, pero va a estar optimizado para las características de como se nos pedio hacer el juego específicamente. El código tiene instrucciones de como se deben cambiar las funciones para adaptar el protocolo para otras especificaciones y tiene funciones alternativas que funcionan con una variedad más grande de especificaciones.
  
# Vocabulario
El vocabulario es simple.
Consiste en binarios de las siguientes estructuras, ocasional con un byte extra al frente que funciona para especificar el tipo de mensaje cuando 

## Mapa de estructuras:
![image](https://github.com/user-attachments/assets/8fdf5b0c-489d-455b-9dd7-c260a131224f)

# Codificación:
Codificamos los archivos antes de mandarlos.
Como no vamos a usar todo el tamaño del char vamos a usar la cantidad mínima de bits que requerimos, 1 para la dirección, 4 para cada componente ubicación (por que solo va hasta 10) y 3 para el tamaño (Por que solo va hasta 5).
Aca hay un ejemplo:
![image](https://github.com/user-attachments/assets/f5b6a516-f004-4314-9a0c-c874e45ea060)
Si hay banderas que nos informan que hace el mensaje, estas serian un byte al principio del mensaje.
Ejemplo:
![image](https://github.com/user-attachments/assets/51d5da3f-f04f-4e63-bbf4-484bfe17f0e3)
## Lista de banderas:
    T = timeout.
    t = turno.
    S = surrender.
    D = le diste.
    d = te dieron.
    G = ganaste.
    P = perdiste.
    H = hundiste.
    A = agua.
    W = wait
    C = Se desconecto el oponente.

# Uso (reglas):
El servidor espera a que se conecten dos usuarios, cuando estos se conectan empieza la secuencia del siguiente párrafo, mientras que el servidor aun recibe más usuarios para emparejarlos. 

Primero se manda el archivo de barcos codificado, sin bandera por que el servidor sabe que el primer mensaje siempre son los barcos.
Después de que ambos jugadores manden sus barcos al primer jugador en mandarlo le manda un mensaje con la bandera de turno y el otro uno con la bandera wait. El jugador que recibió el turno le manda la posición a la que va atacar (como el servidor solo recibe ataques, las banderas no son necesarias acá), el servidor dependiendo de lo que pasa le manda mensajes con banderas a ambos jugadores dependiendo de lo que pase con el ataque. Luego le manda un mensaje con la bandera wait al jugador que mando el ataque y uno con bandera turno al otro.

# Diagramas de Sequencia 

## cliente

![ClientSequence drawio (2)](https://github.com/user-attachments/assets/db963423-50bc-4adc-8ad9-96c3bae2217e)

## Servidor

![Server drawio](https://github.com/user-attachments/assets/a56412a4-895d-4cec-bf09-355afb3fbbd1)

# Diagrama de despliegue

![DespliegueTelematica drawio (2)](https://github.com/user-attachments/assets/44b5d5cb-0795-49cc-9f33-2ca3a04feacb)

