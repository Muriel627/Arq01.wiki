# Introducción

En el primer capítulo se explicó que el rendimiento de una computadora es determinada por tres factores: instrucciones, tiempo de ciclo de clock y el CPI. En el segundo capítulo se explicó sobre los operandos MIPS y x8086. En este capítulo se abordarán los principios y técnicas usadas al implementar un procesador. Se verá el datapath, pipeline en MIPS y conceptos sobre el x86.

# Implementación de MIPS 

Por cada instrucción, los primeros dos pasos para la implementación son idénticos:

1. Fetch (buscar):

- Descripción: El procesador obtiene la instrucción desde la memoria. Esto implica leer la instrucción de la dirección de memoria apuntada por el contador del programa que es como un puntero (Program counter, PC).
- Detalles:
* El contenido del PC es enviado al bus de direcciones de la memoria.
* La memoria lee la dirección y envía la instrucción al bus de datos.
* La instrucción es cargada en el registro de instrucción (Instruction Register, IR).
* El PC es incrementado para apuntar a la siguiente instrucción en la secuencia.

- Ejemplo:

```asm
mov eax, [ebx]
```

Si `PC` está apuntando a esta instrucción, el valor de `PC` se incrementa después de leer la instrucción.

2. Execute (ejecución):

- Descripción: El procesador decodifica la instrucción buscada y realiza la operación correspondiente. Esto puede incluir operaciones aritméticas, lógicas, de memoria, de control de flujo, etc.

- Detalles: 

- La instrucción en el IR es decodificada para determinar qué operación realizar.
- Los operandos necesarios para la instrucción son obtenidos (esto puede involucrar leer registros o memoria).
- La operación especificada por la instrucción es ejecutada.
- Los resultados de la operación son almacenados en los destinos como registros.
- Si la instrucción altera el flujo de control (como un salto o una llamada a subrutina), el PC es actualizado adecuadamente.

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/5d86a8d0-c112-485a-894b-9e641e570759)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/af162db5-8b61-4d05-977a-ce12ba729461)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/4a0ebf6c-78dc-4cb6-80f8-e0acae11c454)

La imagen muestra un diaagrama de flujo de datos de un procesador simple que representa las etapas de fetch y ejecución de una instrucción. 
1. PC (program counter):
- Contiene la dirección de la siguiente instrucción a ser ejecutada.
- Se incrementa en 4 (en una arquitectura típica de 32 bits) para apuntar a la siguiente instrucción secuencial en la memoria.

2. Instruction memory (Memoria de instrucción):
- Contiene el código de las instrucciones del programa.
- La dirección del PC es enviada a la memoria de instrucciones para recuperar la instrucción coreespondiente.
- La instrucción recuperada se envía al siguiente al siguiente componente del procesador.

3. Add (Sumador para el PC)
- Este componente incrementa el valor del PC en 4, para apuntar a la siguiente instrucción de la secuencia.
- El nuevo valor del PC es almacenado nuevamente en el PC.

4. Registers (Registros):
- Un banco de registros que contiene registros utilizados por el procesador.
- La instrucción recuperada de la memoria especifica dos registros fuente y registro destino.
- Los números de los registros fuente son utlizados para leer sus valores.
- El registro destino es donde se almacenará el resultado de la operación.

5. ALU (arithmetic logic unit):
- Realiza operaciones aritméticas y lógicas.
- Toma los valores de los registros fuente como entrada y realiza la operación especificada por la instrucción.

6. Data memory (Memoria de datos):
- Se utiliza para almacenar y recuperar datos durante la ejecución de un programa.
- Las instrucciones de carga y almacenamiento interactúan con la memoria de datos.
- La dirección de memoria y los datos a ser escritos o leídos son gestionados a través de esta memoria.

7. Multiplexores:
- Dirigen el flujo de datos en el procesador.
- Seleccionan entre diferentes fuentes de datos para dirigirlos a la siguiente etapa del flujo de datos.
- En este diagrama, hay multiplexores antes de la ALU y antes de la escritura en los registros para seleccionar las fuentes adecuadas.

**FLUJO DE DATOS**

1. El PC proporciona la dirección de la instrucción actual.
2. La memoria de instrucciones recupera la instrucción de la dirección proporcionada por el PC.
3. La instrucción es decodificada para determinar los registros fuente y destino.
4. Los valores de los registros fuente son leídos y enviados a la ALU.
5. La ALU realiza la operación especificada por la instrucción.
6. El resultado de la ALU es enviado al registro destino o a la memoria de datos.
7. El PC es incrementado en 4 para apuntar a la siguiente instrucción.

# Datapath

Su función principal es realizar las operaciones aritméticas, lógicas y de carga/almacenamiento que las instrucciones del programa especifican. El datapath incluye varios elementos fundamentales como registros, ALU, memoria y multiplexores. 

## Funciones

1. Fetch (captura de la instrucción):
- El PC proporciona la dirección de la instrucción actual.
- La memoria de instrucciones recupera la instrucción de la dirección especificada por el PC.
- El PC se incrementa para apuntar a la siguiente instrucción.

2. Decode (decodificación de instrucción):
- La instrucción recuperada se decodifica para determinar el tipo de operación a realizar y los operandos involucrados.
- Los registros fuente son identificados y sus valores son leídos del banco de registros.

3. Execute (ejecución):
- La ALU realiza la operación especificada por la instrucción utilizando los valores de los registros fuente.
- El resultado de la operación se envía a la etapa de registro destino o memoria de datos.

4. Memory access (acceso a memoria):
- En instrucciones de carga y almacenamiento, se accede a la memoria de datos para leer.

5. Write back (escritura de resultados):
- El resultado de la operación se escribe en el registro destino, completando la ejecución de la instrucción.

## Ejemplo de ciclo de instrucción:

Considerar la intrucción suma en MIPS `add $t0, $t1, $t2`:

1. Fetch:
- El PC apunta a la dirección de la instrucción `add $t0, $t1, $t2`.
- La instrucción es recuperada de la memoria de instrucciones.

2. Decode:
- La instrucción es decodificada para identificar que es una suma.
- Se identifican los registros fuente `$t1` y `$t2`.

3. Execute:
- Los valores de `$t1` y `$t2` son leídos del banco de registros.
- La ALU suma estos valores.

4. Memory access:
- No hay acceso a memoria porque no es necesario a menos que la función sea de carga como `lw`.

5. Write back:
- El resultado de la suma se escribe en el registro `$t0`.

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/5b822a6c-a42e-4761-a8ac-39490ae98035)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/e4ac25a7-db3c-42b7-a4f9-bb4713bea13f)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/03793b2e-bb94-4e8f-bb7d-ac828045f7ea)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/93da4da4-8350-47c7-bf5e-2bf18ca64d86)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/4b03aa90-0f96-442b-be91-1193d7378b1b)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/b7454acf-fcd2-49cd-ab5d-4d052de40a4c)

# Pipelining

Es una técnica de implementación en el cual múltiples instrucciones son superpuestas en ejecución.

## Ejemplo sin pipeline

**Ciclo de lavandería:**

1. Colocar la ropa sucia en la lavadora.
2. Cuando la lavadora termine, colocar la ropa húmeda en el secador.
3. Cuando el secado haya terminado, colocar la ropa en una mesa y doblarla.
4. Cuando se haya terminado de doblar, pregunte a su compañero de cuarto para que ponga la ropa doblada en su lugar

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/065b95ce-6ebc-476f-8a3a-0f23932ea88c)

## Ejemplo con pipeline:

Tan pronto como la lavadora termine de lavar, la siguiente muda de ropa se coloca mientras que anterior muda se está secando. Esta mima paradoja se aplica a los siguientes procesos.
Como se visualiza en la siguiente el tiempo total se reduce a 7 hs.

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/79ee9a2f-7c3c-4e5e-a200-6970bbdcee6e)

# Ejercicio de rendimiento del pipeline

Se usará las siguientes 8 instrucciones: lw, sw, add, sub, and, or, slt y beq. Todas las instrucciones tomarán un ciclo de reloj, el tiempo de operación para este ejemplo son 200 ps para el acceso a la memoria, 200 ps para la operación del ALU y 100 ps para leer o escribir el registro. +

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/a6334152-fa8c-4b34-a8ef-c89e10475ffa)

## Sin pipeline

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/0d79a07d-09f6-4b32-9f27-97800cf62b17)

## Con pipeline

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/ae815a28-b91a-4307-9feb-512cf2976805)


# Riesgos de datos

Los riesgos de datos surgen de la dependencia de una instrucción de otra anterior que aún está en proceso. Supongamos estas instrucciones:
```asm
add $s0, $t0, $t1
sub $t2, $s0, $t3
```
## Forwarding
Los riesgos de datos podían hacer estancar el pipeline ya que necesitamos el registro `$s0` de la suma para restar en la siguiente instrucción. La instrucción add todavía no se escribe el resultado en el registro hasta que llegue a la quinta etapa write back, eso significa que debemos esperar 3 ciclos de reloj. Una solución es esperar a que el ALU cree la suma, de ahí podemos sacar ese resultado (el valor) y utilizarlo en la resta. Esta técnica se le llama forwarding.

![imagen](https://gi+thub.com/Muriel627/1ELE01/assets/160170203/a994a36e-754f-44b1-b750-9f65fe29a48d)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/6089a860-539a-4bce-b6af-fe24a2e875a3)

## Stalling

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/42faf4a9-d1d8-44ce-8e5d-20f873e2efeb)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/c41e5883-2d4f-469d-94cb-f103dd12d5ed)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/79cf7900-f4db-4a74-b204-b88d22a51529)

**Tomando la condicional**

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/37de719d-7871-4fd2-8b3e-19ae57b80e23)

**Sin tomar condicional:**

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/1e5e7d8a-9acb-4a79-9534-2fb2ce91a0e0)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/802c2d38-9206-452b-b9cc-3046e33663db)

# Riesgos estructurales

Un riesgo estructural ocurre cuando una instrucción en una etapa de la tubería no puede proceder debido a que el hardware necesario está siendo utilizado por otra instrucción. Estos riesgos pueden impedir que las instrucciones avancen de manera fluida a través de la tubería, resultando en stalling (detención) de una o más etapas de la tubería.