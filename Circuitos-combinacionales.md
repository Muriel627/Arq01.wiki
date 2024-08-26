Un circuito combinacional consiste en compuertas lógicas cuyas salidas en cualquier momento están determinadas por la combinación actual de las entradas. Las compuertas lógicas aceptan señales de las entradas y generan señales de salidas. Este proceso transforma información binaria, de los datos de entrada dados a los datos de salida requeridos. Cada variable de entrada y salida existe físicamente como una señal binaria que representa 1 o 0. Con `n` variables de entrada existen `2^n` posibles combinaciones de entradas binarias y por ende una salida por cada combinación. Por lo tanto es posible especificar el circuito combinacional como una tabla de verdad. Las variables binarias (1 y 0) se representan físicamente con voltajes eléctricos o algún otro tipo de señal. Las señales se pueden manipular en compuertas lógicas digitales para efectuar funciones requeridas como los sumadores, restadores, comparadores, decodificadores, codificadores y multiplexores.

![image](https://github.com/user-attachments/assets/76b8b0f7-aad3-41fe-8726-8b2d8ca585c8)

# Transistor

Se llama transistor (del inglés: transfer resistor, “resistor de transferencia”) a un tipo de dispositivo electrónico semiconductor, capaz de modificar una señal eléctrica de salida como respuesta a una de entrada, sirviendo como amplificador, conmutador, oscilador o rectificador de la misma.

Es un tipo de dispositivo de uso común en numerosos aparatos, como relojes, lámparas, tomógrafos, celulares, radios, televisores y, sobre todo, como componente de los circuitos integrados (chips o microchips).

Los transistores tienen su origen en la necesidad de controlar el flujo de la corriente eléctrica en diversas aplicaciones, como parte de la evolución del campo de la electrónica. Su antecesor directo fue un aparato inventado por Julius Edgar Lilienfeld en Canadá en 1925, pero no sería hasta mediados de siglo cuando podría implementarse usando materiales semiconductores (en lugar de tubos al vacío).

Los primeros logros en este sentido consistieron en la ampliación de la potencia de una señal eléctrica a partir de conducirla a través de dos puntales de oro aplicados a un cristal de germanio.

El nombre de transistor fue propuesto por el ingeniero estadounidense John R. Pierce, a partir de los primeros modelos diseñados por los Laboratorios Bell. El primer transistor de contacto apareció en Alemania en 1948, mientras que el primero de alta frecuencia fue inventado en 1953 en los Estados Unidos.

Estos fueron los primeros pasos hacia la explosión electrónica de la segunda mitad del siglo XX, que permitieron, entre muchas otras cosas, el desarrollo de las computadoras.

En la construcción de los transistores hoy en día se emplean materiales como germanio (Ge), silicio (Si), arseniuro de galio (GaAs) o aleaciones de silicio y germanio o silicio y aluminio. Dependiendo del material usado, el dispositivo podrá resistir una cantidad determinada de tensión eléctrica y una máxima temperatura de calentamiento por resistencia.

## ¿Cómo funciona un transistor?

Todo transistor se compone de tres elementos: base, colector y emisor.

Los transistores operan sobre un flujo de corriente, operando como amplificadores (recibiendo una señal débil y generando una fuerte) o como interruptores (recibiendo una señal y cortándole el paso) de la misma. Esto ocurre dependiendo de cuál de las tres posiciones ocupe un transistor en un determinado momento, y que son:

- En activa. Se permite el paso de un nivel de corriente variable (más o menos corriente).
- En corte. No deja pasar la corriente eléctrica.
- En saturación. Deja pasar todo el caudal de la corriente eléctrica (corriente máxima).

En este sentido, el transistor funciona como una llave de paso de una tubería: si está totalmente abierto deja entrar todo el caudal del agua, si está cerrado no deja pasar nada, y en sus posiciones intermedias deja pasar más o menos agua.

Ahora bien: todo transistor se compone de tres elementos: base, colector y emisor. La primera es la que media entre el emisor (por donde entra el caudal de corriente) y el colector (por donde sale el caudal de corriente). Y lo hace, a su vez, activada por una corriente eléctrica menor, distinta de la que modulada por el transistor.

De esta manera, si la base no recibe corriente, el transistor se ubica en posición de corte; si recibe una corriente intermedia, la base abrirá el flujo en determinada cantidad; y si la base recibe la suficiente corriente, entonces se abrirá del todo el dique y pasará el total de la corriente modulada.

Se entiende así que el transistor opera como un modo de controlar la cantidad de electricidad que pasa en determinado momento, permitiendo así la construcción de relaciones lógicas de interconexión.

# Not gate

![imagen](https://github.com/user-attachments/assets/bd60a3b1-e5ec-4497-be9c-ba43dc6ddf06)

# And gate

![imagen](https://github.com/user-attachments/assets/50032536-c140-43c0-9132-32a599297549)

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

Se muestra la tabla de verdad con dos entradas `D0` y `D1`, una entrada de selección `S` y una salida `Y`. El multiplexor elige entre las dos entradas basado en la selección: si `S = 0`, `Y = D0`, y si `S = 1`, `Y = D1`. `S` también es llamado control de señal porque controla lo que el mux hace.

**Multiplexer usando lógica de suma de productos**

![image](https://github.com/user-attachments/assets/875efb44-0aa0-4672-b14d-f54fcd6cece1)

**Multiplexer usando buffers tristate**

![image](https://github.com/user-attachments/assets/88121cbd-927a-4191-9ace-7d0b524ee098)

## Multiplexores grandes

Un multiplexor de 4 entradas y una salida. Para esto se necesitan dos señales de control para escoger entre las 4 entradas (ya que, 2^2 = 4). El multiplexor 4:1 puede ser construido por lógica de suma de productos, triestados, decodificadores o varios multiplexers de 2:1.

![imagen](https://github.com/user-attachments/assets/0ca7d458-d893-4ddc-a656-77eb7cd5a94a)

![image](https://github.com/user-attachments/assets/752dc40e-56ac-45d2-a3ce-12694a12d00a)

![image](https://github.com/user-attachments/assets/ed8ab943-a7cf-47f8-bfc2-b767ab53cbcb)

Multiplexores de 16:1 u 8:1 pueden ser construidos mediante la expansión de métodos:

![image](https://github.com/user-attachments/assets/93cc274b-35fe-43f2-91e9-5368ddd8cc36)

![image](https://github.com/user-attachments/assets/a01dd2a8-5ec2-42c9-b99a-035634580dbd)

# Demultiplexor

Un demultiplexor (o demux) es un circuito que toma una única entrada y la dirige a una de varias salidas posibles, dependiendo de los valores en sus líneas de selección.

Puede usarse para seleccionar y activar uno entre varios dispositivos, como encender solo una lámpara en un conjunto de varias lámparas. En una computadora, el demux puede ser parte de la lógica que selecciona una ubicación específica de memoria. En sistemas de comunicación, un demux puede dirigir una señal de datos a una de varias rutas posibles.

![image](https://github.com/user-attachments/assets/b2eaa058-0279-4ebc-a390-e80b2cb21420)

![image](https://github.com/user-attachments/assets/de7df83c-8699-4237-b2ac-f006ee4e3923)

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

# Semi-sumador

Es un circuito aritmético que efectúa la suma de dos dígitos binarios. El circuito tiene dos entradas y dos salidas. Las variables de entrada son los sumandos, y por las variables de salida se obtienen la suma y el acarreo. Asignamos los símbolos X e Y a las dos entradas y S (por Suma) y C (por aCarreo, o Carry) a las salidas. La salida C solo es 1 cuando ambas entradas son 1. La salida S representa el bit menos significativo de la suma.

![image](https://github.com/user-attachments/assets/0cd4f93d-cb57-49c8-8e26-383b4a246f3b)

![image](https://github.com/user-attachments/assets/78eadfdc-b460-4c7b-86f4-d0b146273a70)

# Sumador completo (full-adder)

Un sumador completo es un circuito combinacional que efectúa la suma aritmética de tres bits de entrada. Además de las entradas, tiene dos salidas. Dos de las variables de entrada son X e Y, representan los dos bits significativos al sumar. La tercera entrada Z, representa el acarreo que procede de la posición anterior menos significativa. Se necesitan dos salidas porque la suma de tres bits puede tomar valores entre 0 a 3.

![image](https://github.com/user-attachments/assets/83957831-8811-42e8-afb9-2360fa164bf0)

![image](https://github.com/user-attachments/assets/4bf48664-d9fb-4373-8bf8-df7d6d04a0b2)

# Tiempo

Uno de los problemas más complicados en el diseño de un circuito es el tiempo: hacer que un circuito ejecute rápido. La salida de datos se demora al responder ante una entrada. A continuación se muestra el `delay` entre un cambio de entrada y la siguiente salida. Este diagrama se llama diagrama de tiempo. La transición de alto a bajo (1 a 0) se llama `flanco de caída`. La flecha azul indica que el `flanco de subida` de `Y` es causado por el `flanco de subida` de `A`. Se tiene un retraso desde la mitad de la entrada A hasta la mitad de la salida Y.
Una de las características de los circuitos combinacionales es el delay.

![image](https://github.com/user-attachments/assets/7874c9b5-9e74-4d2b-8ced-b8416e961731) 

# Procedimiento de análisis

- Asegurarse que el circuito sea combinacional y no secuencial: Un circuito combinacional tiene compuertas lógicas sin trayectorias de retroalimentación ni elementos de memoria como los flipflops.
- Armar las funciones del circuito y en base a ello realizar la tabla de verdad.
- Obtener las funciones booleanas simplificadas para cada salida en función de las variables de entrada.
- Hacer el circuito lógico y testearlo.

## Videos

# Ejemplo de conversión de código