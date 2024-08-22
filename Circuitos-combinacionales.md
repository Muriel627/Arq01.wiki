Un circuito combinacional consiste en compuertas lógicas cuyas salidas en cualquier momento están determinadas por la combinación actual de las entradas. Las compuertas lógicas aceptan señales de las entradas y generan señales de salidas. Este proceso transforma información binaria, de los datos de entrada dados a los datos de salida requeridos. Cada variable de entrada y salida existe físicamente como una señal binaria que representa 1 o 0. Con `n` variables de entrada existen `2^n` posibles combinaciones de entradas binarias y por ende una salida por cada combinación. Por lo tanto es posible especificar el circuito combinacional como una tabla de verdad. Las variables binarias (1 y 0) se representan físicamente con voltajes eléctricos o algún otro tipo de señal. Las señales se pueden manipular en compuertas lógicas digitales para efectuar funciones requeridas como los sumadores, restadores, comparadores, decodificadores, codificadores y multiplexores.

![image](https://github.com/user-attachments/assets/76b8b0f7-aad3-41fe-8726-8b2d8ca585c8)

# Tri-estado

Una salida con tres estados posibles es una salida Tri-Estado o Tri-State. Los tres estados son conocidos como Alto (1), Bajo (0) y de Alta Impedancia o Hi-Z. Los dispositivos que utilizan estas salidas constan de una entrada adicional llamada habilitación o Enable para establecer las salidas del dispositivo en el estado de alta impedancia. Si el `enable` está activado entonces se podrá transferir la señal ya sea 1 o 0, si no está activado no pasa ninguna señal. Esto es útil para evitar la corrupción de señales.

![image](https://github.com/user-attachments/assets/d8aa7d60-93b2-4765-b06a-952b30fdb432)

**Ejemplo de corrupción de señales**

Si quiero que la entrada `E2` pase sin que se mezcle con `E1`, entonces debo deshabilitar el enable del primer triestado.

![image](https://github.com/user-attachments/assets/f79f88f1-0704-47e2-9eb5-dc7d06129d76)

![image](https://github.com/user-attachments/assets/4b69db24-68cb-4bbc-9906-6c745ff184b1)

![image](https://github.com/user-attachments/assets/d9d8c5ba-eafe-4642-abc7-0badc30fdbb1)

### Otros ejemplos

- Bus de datos compartido: En sistemas como computadoras, mútiples dispositivos (como la CPU, RAM, y dispositivos entrada/salida) comparten buses de datos. El triestado permite que solo un dispositivo controle un bus a la vez, mientras los otros están en alta impedancia.
- Memoria RAM: En una RAM, las líneas de datos utilizan triestado para desconectar la memoria cuando no está siendo leída o escrita, permitiendo que otros dispositivos usen el bus.
- Multiplexores de buses: En un multiplexor, el triestado se usa para permitir que diferentes señales compartan la misma línea de salida pero solo una señal está activa en un momento dado.

# Multiplexores (mux)

Son muy comunes en los circuitos combinacionales. Estos eligen una salida entre todas las posibles entradas basadas en el valor del bit de selección.

![image](https://github.com/user-attachments/assets/d590061b-c895-485a-9acd-9ba2283d951b)

Se muestra la tabla de verdad con dos entradas `D0` y 
# Codificador

Un codificador o encoder es un circuito digital que convierte una entrada activa de múltiples señales en una salida con un valor binario correspondiente. En otras palabras, un codificador toma una entrada de `2^n` señales y produce una salida de `n` bits.

- Si tienes 8 entradas el codificador generará una salida de 3 bits (ya que 2^3=8)
- Solo una de las entradas debe estar activa a la vez para que el codificador funcione correctamente.
- POr ejemplo, en un codificador de 8 a 3, si la tercera entrada está activa, la salida será el valor binario 011.

Básicamente, es como convertir el número decimal a binario ya que si seleccionas la entrada 1 te devolverá 01, si seleccionas la entrada 2, te devolverá 10.

Los codificadores se utilizan para reducir la cantidad de cables necesarios para transmitir información. Por ejemplo, se tiene un teclado con 16 teclas (4*4) y cada una de estas teclas corresponde a un npumero del 0 al 9 y otras funciones como * o $. Sin un codificador, necesitarías 16 líneas diferentes para cada tecla. Pero al usar el codificador puedes reducir este número.

![Codificador](https://github.com/user-attachments/assets/9719c374-f3a9-40f4-9322-f771e3d76041)

### Funcionamiento

- El codificador recibe las señales de las 16 posibles combinaciones de teclas presionadas Cada entrada al codificador representa una tecla específica.
- El codificador genera una salida de 4 bits (porque 2^4 = 16), que representa el número o símbolo asociado con la tecla presionada.
- Por ejemplo, si presionas la tecla `5`, el codificador genera la salida binaria `0101`.
- El código binario se envía al microprocesador del dispositivo, que interpreta la señal y realiza la acción correspondiente, como mostrar el número en la pantalla o realizar una llamada.
- En lugar de 16 líneas, solo se necesita 4 para transmitir la información, lo que simplifica el diseño del circuito y reduce el costo.

### Ejemplos

- Control remoto: Codifica el botón presionado en una señal binaria que se envía al receptor del televisor.
- Selector de fuente de audio/video: Selecciona entre varias entradas de audio o videoy codifica la entrada seleccionada para enviarla a la salida común.
- Sistema de alarmas: Codifica señales de diferentes sensores (como movimiento, fuego) en una señal que se envía al panel central para identificar la fuente de alerta.
- Elevadores: Codifica el número del piso solicitado por un usuario y envía el código binario al controlador del ascensor para dirigirlo al piso correcto.
- Multiplexores: Un codificador puede funcionar como un mux al seleccionar una de varias entradas de datos para ser transmitida a través de una única línea.

# Decodificador 

Un decodificador es lo contrario a un codificador. 
![image](https://github.com/user-attachments/assets/4913d200-6623-4afa-b460-83db23c9380c)

![image](https://github.com/user-attachments/assets/8fed962e-eb5a-4d84-8269-8a258a764cc1)

![image](https://github.com/user-attachments/assets/01e9a420-3eff-4fe1-a879-e0574c29ba62)

![image](https://github.com/user-attachments/assets/c44b81d6-8fed-4e30-b96c-cebde9741260)

# Codificador con prioridad

Es un circuito combinacional que implementa una función de prioridad. La función del codificador con prioridad es tal que si dos o más entradas son iguales a 1 al mismo tiempo, aquella que tenga mayor prioridad tomará la delantera. Recuerda que en el codificador normal solo se podía seleccionar una entrada como 1. En este caso del codificador con prioridad, se puede seleccionar varias entradas como uno. 

![image](https://github.com/user-attachments/assets/0ea33443-af4e-41a6-a412-2ec4e76cbf31)

![image](https://github.com/user-attachments/assets/ca20e98f-7568-49a5-aa45-5d926fddaec8)

![image](https://github.com/user-attachments/assets/84a75292-1f61-4652-a46a-cec60b424ef6)

# Decodificador de pantalla de siete segmentos

Este decodificador tiene 4 bits de entrada y produce siete salidas para controlar los diodos emisores de luz desde el dígito 0 al 9. Las siete salidas son llamados segmentos de la letra `a` hasta `g`. 

![image](https://github.com/user-attachments/assets/f8344194-0569-423b-abc3-8f589924c1eb)

![image](https://github.com/user-attachments/assets/11d3029f-a0eb-4985-8ecf-d9d10d5b2f13)

![image](https://github.com/user-attachments/assets/917699d4-94fd-471e-a311-b078e6d36f44)

# Procedimiento de análisis

- Asegurarse que el circuito sea combinacional y no secuencial: Un circuito combinacional tiene compuertas lógicas sin trayectorias de retroalimentación ni elementos de memoria como los flipflops.
- Armar las funciones del circuito y en base a ello realizar la tabla de verdad.
- Obtener las funciones booleanas simplificadas para cada salida en función de las variables de entrada.
- Hacer el circuito lógico y testearlo.

## Videos

# Ejemplo de conversión de código