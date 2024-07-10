# Introducción

Una aplicación como un sistema de base de datos puede consistir en millones de líneas de código. El hardware en una computadora solo puede ejecutar simples instrucciones de bajo nivel. De ir a una aplicación compleja a simples instrucciones envuelve considerables capas de software que interpreta o traduce las operaciones de alto nivel a instrucciones para la computadora. Esta es una buena idea de abstracción.
En esta imagen muestra las capas de software organizados primeramente en una jerarquía, siendo las aplicaciones el anillo externo, y una variedad de sistemas de software ubicado en el medio entre el hardware y las aplicaciones de software. Existen muchos tipos de sistemas de software, pero hay dos tipos que son centrales para una computadora hoy en día: un sistema operativo y un compilador. Un sistema operativo interactúa entre la aplicación de un usuario y el hardware y proporciona una variedad de servicios y funciones supervisoras. Las funciones más importantes:
- Manejo básico de operaciones básicas de entrada y salida.
- Asignar almacenamiento y memoria.
- Proporcionar el uso compartido protegido de la computadora entre miles de aplicaciones usándolo simultáneamente.

`Sistema de software`: Software que proporciona servicios que son útiles, incluyendo sistemas operativos, compiladores, cargadores y ensambladores.

`Sistema operativo`: Programa supervisor que maneja los recursos de una computadora para el beneficio de los programas que se ejecutan.

Ejemplo de sistemas operativos: Linux, iOS y Windows.

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/9d93194c-0229-4b43-ac67-d9f58d052d65)

`Compiladores`: Programa que traduce el lenguaje del programa escrito como C, C++, Java, en instrucciones que el hardware pueda ejecutar (assembly language).

# De lenguaje de alto nivel a lenguaje de hardware

En realidad se le debe mandar señales eléctricas a la computadora para que lo "lea", esto se traduce como 0 y 1. La computadora entiende esos dos números, lo cual "1" significa true y "0" false. En otras palabras, el "1" es una señal eléctrica y el "0" no manda señal. Los primeros programadores se comunicaban con las computadoras con el sistema binario (0s y 1s) pero esto era demasiado tedioso, por lo cual se inventó una notación cercana a lo que los humanos puedan entender, y luego se crearon programas que traducían estas notaciones al lenguaje bianrio. El primer programa fue `assembler`. Este programa traducía las notaciones a la versión binaria. Ejemplo:

`add A, B`

entonces el `assembler` lo traduciría así `1000110010100000`. Luego ese lenguaje se llamraría lenguaje ensamblador. El lenguaje binario se conoce como lenguaje de máquina(0's y 1's).

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/cb3d9c35-b569-4f62-b492-dec5d94b9305)

# Componentes clásicos de una computadora

Los cinco componentes de una computadora son entradas, salidas, memoria, datapath (ruta de datos) y control, estos dos útltimos combinados es el procesador. Esta imagen representa la organización estándar de una computadora. Esta organización es independiente del hardware.

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/18e0f61e-e9d6-4e1d-8db4-41c416c1fd61)

`Circuito integrado`: LLamado chip. Dispositivo que combina docenas de millones de transistores.

`Procesador central unitario (CPU)`: LLamado procesador. Parte activa de la computadora que contiene el datapah y el control. Estos agregan números, números de pruebas, señales I/O de dispositivos, etc. 

`Datapath`: Componente del procesador que realiza operaciones aritméticas.

`Control`: Componente del procesador que manda al datapath, la memoria, y los dispositivos I/O acuerdo a las instrucciones del programa.

`Memoria`: Área de almacenamiento en la cual los programas son mantenidos cuando se están ejecutando y contiene la data de los programas.

`DRAM (dynamic random access memory)`: Memoria construida como un circuito integrado (chip) que proporciona el acceso random a cualquier ubicación.

## Abriendo la caja

Este iPad muestra los 5 componentes de una computadora. El dispositivo I/O que incluye pantalla LCD multitáctil capacitiva (entrada/salida), una cámara frontal (entrada), una cámara trasera (entrada), micrófono (entrada), toma de auriculares (entrada/salida), altavoces (salida), acelerómetro (entrada), giroscopio (entrada), red WI-fi (entrada/salida), red bluetooth (entrada/salida). El data path, contro y la memoria son pequeños componentes.

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/a457dbdb-dc8f-4268-a9f5-6121261bd008)

En conclusión, El hardware se refiere a todos los componentes físicos de un sistema informático. Estos componentes son tangibles y se pueden tocar, a diferencia del software, que consiste en programas y datos que se ejecutan en el hardware. El hardware es esencial para el funcionamiento de cualquier dispositivo informático, ya que proporciona la base física sobre la que se ejecuta el software.

### Clasificación del Hardware:

#### 1. **Hardware de Procesamiento**
   - **Unidad Central de Procesamiento (CPU)**: Es el cerebro del ordenador, responsable de realizar cálculos y ejecutar instrucciones.
   - **Unidad de Procesamiento Gráfico (GPU)**: Maneja el procesamiento de gráficos y video, esencial para tareas de renderizado gráfico y juegos.

#### 2. **Hardware de Almacenamiento**
   - **Memoria RAM (Memoria de Acceso Aleatorio)**: Memoria volátil que almacena datos temporales y programas en ejecución.
   - **Disco Duro (HDD) y Unidad de Estado Sólido (SSD)**: Dispositivos de almacenamiento no volátil para guardar datos y programas a largo plazo.
   - **Unidades de Memoria Flash (USB)**: Dispositivos portátiles de almacenamiento de datos.

#### 3. **Hardware de Entrada**
   - **Teclado**: Dispositivo para introducir datos y comandos en el sistema.
   - **Ratón**: Dispositivo apuntador para interactuar con la interfaz gráfica.
   - **Escáner**: Convierte documentos físicos en formato digital.
   - **Micrófono**: Captura sonido y voz.
   - **Cámaras**: Capturan imágenes y video.

#### 4. **Hardware de Salida**
   - **Monitor**: Dispositivo que muestra información visual generada por el ordenador.
   - **Impresora**: Produce copias físicas de documentos digitales.
   - **Altavoces**: Emiten sonido.
   - **Auriculares**: Dispositivo personal de salida de audio.

#### 5. **Hardware de Entrada/Salida**
   - **Pantalla Táctil**: Combina las funciones de entrada y salida, permitiendo al usuario interactuar directamente con la visualización.
   - **Red Wi-Fi y Bluetooth**: Permiten la transferencia de datos entre dispositivos y redes.

#### 6. **Hardware de Comunicación**
   - **Tarjeta de Red (NIC)**: Conecta el ordenador a una red (por ejemplo, Ethernet).
   - **Módem**: Dispositivo que convierte señales digitales a analógicas y viceversa para la transmisión de datos a través de líneas telefónicas.

#### 7. **Hardware de Interconexión**
   - **Placa Base (Motherboard)**: La principal tarjeta de circuito que conecta todos los componentes de hardware y permite la comunicación entre ellos.
   - **Buses**: Conjuntos de cables que transfieren datos entre los componentes del hardware.

### Funciones Principales del Hardware:

1. **Procesamiento de Datos**: Realizar cálculos y ejecutar instrucciones.
2. **Almacenamiento de Datos**: Guardar datos y programas de forma temporal o permanente.
3. **Entrada de Datos**: Introducir datos y comandos en el sistema.
4. **Salida de Datos**: Presentar datos procesados al usuario.
5. **Comunicación de Datos**: Transferir datos entre dispositivos y redes.
6. **Interconexión**: Facilitar la comunicación y coordinación entre los diferentes componentes de hardware.

### Ejemplos de Hardware:

- **CPU**: Intel Core i7, AMD Ryzen.
- **GPU**: NVIDIA GeForce, AMD Radeon.
- **RAM**: DDR4 8GB, DDR5 16GB.
- **Discos Duros**: Seagate Barracuda (HDD), Samsung 970 EVO (SSD).
- **Periféricos de Entrada**: Logitech MX Master (ratón), Corsair K95 (teclado).
- **Periféricos de Salida**: Dell UltraSharp (monitor), HP LaserJet (impresora).

El hardware forma la base física de cualquier sistema informático y trabaja en conjunto con el software para realizar tareas y operaciones complejas, desde las más simples, como escribir un documento, hasta las más complejas, como renderizar gráficos en 3D o ejecutar algoritmos de inteligencia artificial.


# Relative performance de una computadora (rendimiento)

Si una computadora A corre un programa en 10 segundos y una computadora B corre el mismo programa en 15 segundos, qué tan rápido es A que B?

Sabemos que A es n veces más rápido que B si:

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/b42e46cd-3e24-476e-b20c-87675b135c70)

El ratio del rendimiento (performance A/performance B) es 15/10=1.5. O sea, A es 1.5 veces más rápido que B. También, B es 1.5 veces más lenta que A.

# Rendimiento del CPU

Nuestro programa corre en 10 segundos en una computadora A que tiene un clock de 2GHz. Estamos tratando de ayudar al diseñador de la computadora construir una computadora B que correrá el programa en 6 segundos. El diseñador ha determinado que es posible incrementar la frecuencia del clock, pero este incremento afectará al resto del diseño del CPU, causando que B requiera 1.2 veces más ciclos de clocks que la computadora A para correr el programa. ¿A qué frecuencia de reloj deberíamos indicarle al diseñador?

Encontremos el número de ciclos de clock requerido en el programa A. El clock rate es la frecuencia del reloj en Hz:

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/af053267-5c20-4be6-bc05-a4a04e24014c)

El tiempo del CPU de la computadora B puede ser encontrada con esta ecuación:

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/fe7066f8-5f22-4f1c-90b8-6099ee4da90b)

Para que el programa dure 6 segundos en ejecutarse, B debe tener una frecuencia de clock de 4 GHz.

# Rendimiento de la instrucción

Supongamos que tenemos dos implementaciones de la misma instrucción. Computadora A tiene un tiempo de ciclo de reloj de 250 ps y un CPI (ciclos por instrucción) de 2 para un programa. Computadora B tiene un tiempo de ciclo de reloj de 500 ps y un CPI de 1.2 para el mismo programa. ¿Cuál computadora es más rápida parara este programa y por cuánto?

Sabemos que cada computadora ejecuta la misma cantidad de instrucciones. Llamemos I =instrucciones. Encontremos el número de ciclos para el CPU.

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/0dc0c5d8-b53d-4c4a-b05c-48b9cb373a21)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/0e67451f-b23d-4c29-816f-55caed53fc95)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/b1245188-8973-4cd9-ad7c-0c447faeb5c2)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/45bac127-db44-43d2-896e-6f5078476960)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/5317a548-b873-42f1-9344-465b2a0dffc4)

# Ecuación clásica

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/31a7b616-c9c8-400a-b468-6ceff3ccacbb)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/16e57dc9-88e1-4a52-a502-f7cc511735e3)

