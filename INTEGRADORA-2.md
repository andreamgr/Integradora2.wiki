
# VELOCIDAD DE REPRODUCCIÓN
 
# Descripción 
Con la ayuda del programa desarrollado en la práctica 4, el equipo deberá implementar 3 velocidades de reproducción de su melodía, para cada una de las tres canciones almacenadas:

* normal 
* media
* rápida
 
# Objetivo
Evaluar los conocimientos adquiridos en las 3 prácticas previas

# Materiales
Protoboard
![](https://github.com/andreamgr/Integradora2/blob/main/protoboard.jpg)
PIC18F4550
![](https://github.com/andreamgr/Integradora2/blob/main/PIC18.jpg)
Bocina
![](https://github.com/andreamgr/Integradora2/blob/main/audifonos.jpg)
# Desarrollo 
1. Declaramos las variables que vamos a utilizar, tomamos como base el código de la práctica pasada. 
![](https://github.com/andreamgr/Integradora2/blob/main/1.jpeg)
2. Utilizamos las dos funciones ya mencionadas en la practica pasada que son: _tocar_nota_ y _silencio_, junto con la configuración del _Timer 0_.
![](https://github.com/andreamgr/Integradora2/blob/main/2.jpeg)
3. En esta parte creamos una cadena con las notas de la melodía que escogimos con su factor correspondiente. 
![](https://github.com/andreamgr/Integradora2/blob/main/3.jpeg)
4. Utilizamos este ciclo _for_ para ir leyendo las 44 notas, lo primero que valora es ver si es nota o silencio, una vez teniendo ese dato, se multiplica por la variable _vel_, la velocidad se ve en el _switch_ en donde pregunta si presionaste el botón RB0 el cual decide la velocidad de la melodía. 
![](https://github.com/andreamgr/Integradora2/blob/main/4.jpg)
En esta parte es en donde pregunta si es _silencio_ o _tocar_nota_  para poder entrar multiplicar la variable _vel_ por el factor. 
![](https://github.com/andreamgr/Integradora2/blob/main/4.1.jpeg)
5. Igualmente hicimos la prueba de nuestro código en Proteus.
![](https://github.com/andreamgr/Integradora2/blob/main/5.jpeg)

# Preguntas y resultados
1.¿Cómo se definen los elementos que determinan las 3 diferentes velocidades de reproducción de melodía?
Para definir la velocidades de reproducción hicimos uso del registro T2CON que es el que define al timer, en este caso el timer 2. Como sabemos el bit mas significativo no está implementado por lo que haremos un "don't care", los siguientes 4 bits T2CON<6:3> son los que definen nuestro postscaler en este caso simple usé un post-scaler con valor de 8 que en binario, para este registro es T2CON<6:3> "0111", posteriormente el bit 2 lo ponemos en 0 para que no inicie el timer2 y lo podamos usar después, y los bits menos significativos T2CON<1:0> son los bits del prescaler que nos ayudan a "aumentar" la velocidad de la melodía.

2.Presenta el diagrama de flujo del programa desarrollado

![Práctica integradora 2](https://user-images.githubusercontent.com/88679162/137375793-083736a0-da08-418a-8676-c4d7b5da3877.png)

# Video Final
En el siguiente video se muestra la demostración de forma física.
**https://youtube.com/shorts/zvnBjVFp8_o?feature=share**

