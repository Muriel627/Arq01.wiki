Los circuitos secuenciales incluyen elementos de almacenamiento, que requieren que el sistema  se describa en términos de lógica secuencial. Un ejemplo sería un circuito digital con un subcirtuito combinacional al que se conecta elementos de almacenamiento para formar una trayectoria de retroalimentación. Los elementos de almacenamiento son dispositivos capaces de guardar información binaria. Las entradas externas junto con el estado actual de los elementos de almacenamiento, determinan el valor binario de las salidas.

![imagen](https://github.com/user-attachments/assets/a903e98a-f673-4f68-b125-b864ce9dd8d7)

Hay dos tipos de circuitos secuenciales, sincrónico y asincrónico. El sincrónico es un sistema cuyo comportamiento se define conociendo sus señales en instantes discretos. El asincrónico depnde de las señales de entrada en cualquier instante dado y del orden en que cambian las entradas.
El sistema sincrónico es un tipo de sistema en el cual las operaciones y el flujo de datos están controlados por un reloj común. Este reloj genera pulsos regulares que sincronizan las actividades de todos los componentes del sistema. Es decir, todos los cambios de estado en el sistema ocurren en momentos específicos determinados por el reloj, lo que asegura que las señales se propaguen de manera controlada y ordenada.
- Procesadores de Computadoras: La mayoría de los procesadores utilizan un reloj central que sincroniza las operaciones dentro del chip.
- Memorias RAM: Los accesos a la memoria y las transferencias de datos dentro de la RAM se realizan en sincronía con un reloj.
- Flipflops: Un flipflop es un dispositivo binario de almacenamiento que puede almacenar un bit de información.
- Circuitos Digitales: Muchos circuitos digitales, como los contadores y los registros, funcionan sincrónicamente.

El sistema asincrónico es un tipo de sistema en el cual las operaciones y el flujo de datos no dependen de un reloj común. En lugar de eso, los eventos ocurren en función de la disponibilidad de las señales de entrada y las condiciones locales de cada componente. Es decir, cada componente realiza sus operaciones tan pronto como las entradas necesarias estén disponibles, sin esperar un pulso de reloj.

![imagen](https://github.com/user-attachments/assets/68c7077c-343a-4de5-b0aa-b4a9edc0f6bf)

# Latches

Un circuito flip-flop puede mantener un estado binario indefinidamente, hasta que una señal de entrada le indique que debe cambiar de estado. Las diferencias entre los diversos flipflops radincan en el número de entradas que tienen y en la forma en que las señales afectan el estado binario. Los latches son circuitos báscios con los que se construye el flipflop. Se utiliza para diseñar circuitos asincrónicos. 

# Flipflop D

Se representa la construcción de un flip flop D con dos latches D y un inversor. EL primer latch es el amo, y el segundo, el esclavo. 

![imagen](https://github.com/user-attachments/assets/0ca5bf25-e833-426c-984b-32fab4ee4e5f)

![imagen](https://github.com/user-attachments/assets/d95cdaf6-3ad0-4ec3-99f7-1e4497294a9d)

![imagen](https://github.com/user-attachments/assets/52358fe0-723e-4efa-84fb-ac01ee07f388)

![imagen](https://github.com/user-attachments/assets/296cdedc-aaf6-4469-8ec9-2dd9873a7b3e)

![imagen](https://github.com/user-attachments/assets/4fc2ca62-67af-4b74-bd8a-f789643c748c)

# Registros

Un circuito secuencial con reloj consiste en un grupo de flip-flops y compuertas combinacionales conectados para formar un camino de retroalimentación. Los circuitos que incluyen flipflops por lo regular se clasifican según la función que desempeñan. Dos de estos cicuitos son los registros y los contadores.
Un registro es un grupo de flipflops. Cada flipflop puede almacenar un bit. Un registro de n bits consiste en un grupo de n flipflops capaces de almacenar n bits de información binaria. Un registro consiste en un grupo de flipflop y compuertas que determinan cómo esa información se tranfiere al registro. Los registros son componentes fundamentales en los circuitos digitales y microprocesadores, utilizados para almacenar y manipular datos de manera temporal. Son un tipo especial de memoria que puede retener una cantidad fija de bits (como 8, 16, 32, etc.) y se utilizan para realizar operaciones rápidas y eficientes dentro de una CPU u otros dispositivos lógicos. Los registros no solo almacenan datos, sino que también pueden ser utilizados para realizar operaciones específicas, como el conteo, desplazamiento de bits (shift), operaciones aritméticas, y almacenamiento temporal de resultados intermedios durante la ejecución de instrucciones.

Tipos de Registros:

    Registros de Propósito General: Utilizados para almacenar datos temporales durante la ejecución de un programa. Ejemplos incluyen los registros AX, BX, CX, y DX en la arquitectura x86.
    Registros de Propósito Especial: Estos registros tienen funciones específicas dentro de la CPU:
        Registro de Instrucción (IR): Almacena la instrucción que se está ejecutando actualmente.
        Contador de Programa (PC): Mantiene la dirección de la siguiente instrucción que se va a ejecutar.
        Registro Acumulador (ACC): Utilizado para operaciones aritméticas y lógicas.
        Registro de Desplazamiento (Shift Register): Permite desplazar los bits almacenados en él hacia la izquierda o derecha.
    Registros de Estado o Flags: Almacenan información sobre el estado de la CPU o de las operaciones recientes, como el resultado de una operación aritmética (por ejemplo, si fue cero, negativo, etc.).

Funciones de los Registros:

    Almacenamiento Temporal: Los registros se utilizan para mantener temporalmente datos durante el procesamiento, como los operandos para una operación aritmética.
    Control del Flujo de Ejecución: Los registros como el contador de programa (PC) son cruciales para controlar el flujo de ejecución de instrucciones en un programa.
    Operaciones de Entrada/Salida: Los registros se pueden utilizar para almacenar datos que se están transfiriendo entre la CPU y otros dispositivos periféricos.

Ejemplos de Uso:

    Registros en un Procesador: Un procesador utiliza registros para almacenar datos mientras realiza cálculos. Por ejemplo, durante una operación de suma, los números a sumar podrían ser cargados en registros, la operación se realiza, y el resultado se almacena nuevamente en un registro.
    Registros en Circuitos Digitales: En circuitos digitales, los registros se pueden utilizar para mantener el estado de un sistema, contar eventos, o almacenar datos intermedios durante el procesamiento de señales.

Un contador es un registro que pasa por una sucesión predeterminada de estados. 
El más sencillo consiste en solo flipflops sin compuertas.
 

Se muestra un registro co cuatro flipflops D.

![imagen](https://github.com/user-attachments/assets/c334c901-ae86-4e46-b9d8-4e4897e72bf2)




