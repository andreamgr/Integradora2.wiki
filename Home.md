
# Práctica integradora 2
Velocidad de reproducción
 
## Descripción 
Con la ayuda del programa desarrollado en la práctica 4, el equipo deberá implementar 3 velocidades de reproducción de su melodía, para cada una de las tres canciones almacenadas:

normal 
media
rápida
 
## Objetivo
Evaluar los conocimientos adquiridos en las 3 prácticas previas
Material
Protoboard
PIC18F4550
Bocina
 
## Preguntas y resultados
1.	¿Cómo se definen los elementos que determinan las 3 diferentes velocidades de reproducción de melodía?
Para definir la velocidades de reproducción hicimos uso del registro T2CON que es el que define al timer, en este caso el timer 2. Como sabemos el bit mas significativo no está implementado por lo que haremos un "don't care", los siguientes 4 bits T2CON<6:3> son los que definen nuestro postscaler en este caso simple usé un post-scaler con valor de 8 que en binario, para este registro es T2CON<6:3> "0111", posteriormente el bit 2 lo ponemos en 0 para que no inicie el timer2 y lo podamos usar después, y los bits menos significativos T2CON<1:0> son los bits del prescaler que nos ayudan a "aumentar" la velocidad de la melodía.


2.	Presenta el diagrama de flujo del programa desarrollado
 
## Adjuntos a reportar
1. Escribir su reporte en github e incluir un video demostrativo con la operación de la práctica

