La **localidad espacial** y la **localidad temporal** son dos principios fundamentales en la arquitectura de computadoras que explican los patrones de acceso a la memoria y se utilizan para optimizar el rendimiento de los sistemas de memoria, incluyendo cachés. Estos principios ayudan a predecir y mejorar la eficiencia de la jerarquía de memoria en los sistemas informáticos.

### Localidad Temporal

**Localidad temporal** se refiere a la tendencia de un programa a acceder repetidamente a las mismas ubicaciones de memoria dentro de un corto período de tiempo. En otras palabras, si una ubicación de memoria ha sido referenciada recientemente, es probable que se vuelva a referenciar en un futuro cercano.

#### Ejemplo de Localidad Temporal
```c
int sum = 0;
for (int i = 0; i < 1000; i++) {
    sum += array[i];
}
```
En este bucle, la variable `sum` se accede en cada iteración, demostrando localidad temporal. Como `sum` se accede repetidamente, es probable que permanezca en la caché, mejorando el rendimiento.

### Localidad Espacial

**Localidad espacial** se refiere a la tendencia de un programa a acceder a ubicaciones de memoria que están cerca entre sí en un corto período de tiempo. En otras palabras, si una ubicación de memoria es referenciada, es probable que las ubicaciones de memoria adyacentes también se referencien en un futuro cercano.

#### Ejemplo de Localidad Espacial
```c
for (int i = 0; i < 1000; i++) {
    array[i] = array[i] * 2;
}
```
En este bucle, se accede a elementos consecutivos del arreglo `array`. Debido a la localidad espacial, es probable que si `array[i]` es accedido, `array[i+1]` también será accedido pronto. Las cachés pueden aprovechar esto cargando bloques contiguos de memoria en lugar de una sola ubicación, mejorando el rendimiento.

### Importancia en el Diseño de Cachés

Los principios de localidad espacial y temporal son cruciales para el diseño de cachés. Las cachés explotan estos principios para mejorar la eficiencia del acceso a la memoria:

1. **Localidad Temporal:**
   - Las cachés mantienen los datos recientemente utilizados cerca del procesador, bajo la suposición de que estos datos se volverán a necesitar pronto.
   
2. **Localidad Espacial:**
   - Las cachés cargan bloques de datos (líneas de caché) en lugar de datos individuales, aprovechando el hecho de que los datos cercanos en memoria tienden a ser accedidos juntos.

### Ejemplo de Aprovechamiento en Cachés

- **Localidad Temporal:** Si una instrucción o dato específico se accede repetidamente dentro de un corto período, permanecerá en la caché, reduciendo el tiempo de acceso en futuras referencias.
- **Localidad Espacial:** Al cargar una línea de caché completa, se traen múltiples datos contiguos al caché, aumentando la probabilidad de que los próximos accesos a la memoria sean resueltos rápidamente sin tener que ir a la memoria principal.

### Aplicación Práctica

- **Optimización de Código:** Los programadores pueden escribir código que aproveche mejor la localidad, por ejemplo, procesando datos de manera contigua o reutilizando variables frecuentemente.
- **Diseño de Algoritmos:** Los algoritmos pueden diseñarse para maximizar el uso de datos cercanos y minimizar los accesos a memoria dispersos.

Aprovechamos el principio de localidad implementando la memoria de una computadora como lo es la jerarquía de memoria.

# Qué es una jerarquía de memoria

Es una estructura que utiliza múltiples niveles de memoria. Mientras la distancia del procesador (CPU) a la memoria aumenta, el acceso también aumenta. El acceso a la memoria es más rápida en el CPU y la más lenta es en el disco magnético.

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/9c77c41e-1372-41d5-b409-086a9c968a21)

Claro, aquí tienes una explicación detallada de estos términos clave relacionados con la caché en la arquitectura de computadoras:

### 1. Hit Rate (Tasa de Aciertos)

**Definición:** 
El hit rate es el porcentaje de accesos a memoria que son resueltos exitosamente dentro de la caché.

**Fórmula:**
\[ \text{Hit Rate} = \frac{\text{Número de aciertos en caché}}{\text{Número total de accesos a memoria}} \times 100 \]

**Ejemplo:**
Si en un programa hay 1000 accesos a memoria y 950 de esos accesos se resuelven en la caché, el hit rate sería:
\[ \text{Hit Rate} = \frac{950}{1000} \times 100 = 95\% \]

### 2. Miss Rate (Tasa de Fallos)

**Definición:** 
El miss rate es el porcentaje de accesos a memoria que no pueden ser resueltos en la caché y, por lo tanto, requieren acceso a la memoria principal.

**Fórmula:**
\[ \text{Miss Rate} = \frac{\text{Número de fallos en caché}}{\text{Número total de accesos a memoria}} \times 100 \]

**Relación con el Hit Rate:**
\[ \text{Miss Rate} = 1 - \text{Hit Rate} \]

**Ejemplo:**
Siguiendo el ejemplo anterior, si el hit rate es 95%, el miss rate sería:
\[ \text{Miss Rate} = 1 - 0.95 = 0.05 = 5\% \]

### 3. Hit Time (Tiempo de Acierto)

**Definición:** 
El hit time es el tiempo que tarda la caché en entregar los datos al procesador cuando se produce un acierto. Incluye el tiempo para acceder a la caché y transferir los datos.

**Componentes del Hit Time:**
- Tiempo de acceso a la caché.
- Tiempo para determinar si el acceso es un acierto.
- Tiempo para transferir los datos al procesador.

**Ejemplo:**
Si una caché tiene un tiempo de acceso de 2 nanosegundos y tarda 1 nanosegundo en transferir los datos al procesador, el hit time sería de 3 nanosegundos.

### 4. Miss Penalty (Penalización por Fallo)

**Definición:** 
El miss penalty es el tiempo adicional que se requiere para obtener los datos de la memoria principal cuando ocurre un fallo en la caché.

**Componentes del Miss Penalty:**
- Tiempo para detectar el fallo en caché.
- Tiempo para acceder a la memoria principal.
- Tiempo para transferir los datos desde la memoria principal a la caché y luego al procesador.

**Ejemplo:**
Si un fallo en caché tarda 50 nanosegundos en detectarse, 100 nanosegundos en acceder a la memoria principal y 10 nanosegundos en transferir los datos a la caché, el miss penalty sería de 160 nanosegundos.

### 5. Block (Bloque de la Caché)

**Definición:** 
Un bloque de la caché (también llamado línea de caché) es la unidad de almacenamiento en la caché. Un bloque contiene una copia de los datos de una parte de la memoria principal.

**Componentes de un Bloque de Caché:**
- **Etiqueta (Tag):** Identifica cuál parte de la memoria principal está almacenada en este bloque.
- **Datos (Data):** Los datos reales copiados de la memoria principal.
- **Bits de Estado (Estado):** Bits adicionales para controlar el estado del bloque, como bits de validez y de suciedad (dirty bits).

**Ejemplo:**
En una caché con un tamaño de bloque de 64 bytes, cada bloque contendrá 64 bytes de datos de la memoria principal, junto con la etiqueta y los bits de estado.

### Resumen

- **Hit Rate:** Alta tasa de aciertos indica que la mayoría de los accesos a memoria son resueltos por la caché.
- **Miss Rate:** Baja tasa de fallos es deseable, indicando menos accesos a la memoria principal.
- **Hit Time:** Tiempo necesario para obtener datos de la caché durante un acierto.
- **Miss Penalty:** Tiempo adicional requerido cuando ocurre un fallo en la caché.
- **Block:** Unidad de almacenamiento de datos en la caché, que incluye etiqueta, datos y bits de estado.

### Relación y Optimización

El rendimiento de la caché puede mejorarse aumentando el hit rate y disminuyendo el miss penalty. Esto puede lograrse mediante un diseño eficiente de la caché, como una mayor capacidad, bloques más grandes y políticas de reemplazo y escritura eficientes.

En resumen, los principios de localidad tienden a ser reusados. La jerarquía de la memoria aprovecha el principio de localidad temporal al mantener los elementos de datos a los que se accedió más reciente más cerca al procesador. Luego, para el caso de localidad espacial, se aprovecha moviendo bloques que contienen múltiples palabras contiguas en la memoria a los niveles superiores de la jerarquía.

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/816bcd02-29c7-478c-a86a-3a1ed12adf8e)

# Tecnologías de memoria

- DRAM (dynamic random access memory) menos costos que la SRAM.
- Cachés
- SRAM (static random access memory)
- Memoria Flash- memoria no volátil usada en los celulares.
- Disco magnético

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/2ea75ad7-32fb-435b-9b56-176afd7dba68)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/10321afc-23af-449c-9e13-84db4992db63)

## SRAM 

Son circuitos integrados que son arreglos de memoria. No necesitan refrescarse por eso el tiempo de acceso es cercana a la de un ciclo de tiempo. SRAMs está hecho típicamente por seis a ocho transistores por bit para prevenir que la información se pierda.

## DRAM

Los valores que son almacenados en la DRAM  duran poco tiempo debido a que la DRAM utiliza un capacitor, por ende estos se descargad y por cosiguiente también se pierde el valor.

## Memoria flash

Tipo de memoria de solo lectura programable y borrable eléctricamente (EEPROM). Es similar a la tecnología EEPROM pero en cambio, en la flash las escrituras pueden desgastar los bits de su memoria. Para lidear con esto, estas memorias incluyen un controlador para distribuir las escrituras remapeando los bloques que han sifo escritos muchas veces a bloques menos usados. Esta técnica se llama nivelación de desgaste.

## Discos magnéticos

Consiste en una colección de platos, que rotan el huso de 5400 a 15000 revoluciones por minuto. Los platos de metales son cubiertos de material magnético. Cada superficie del disco está dividido en círculos concéntricos llamados tracks. Cada track está dividido en sectores que contienen información, pueden tener miles de sectores. 

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/7376abef-7b55-47f1-b51e-38a59b1d9950)

# Los cachés básicos

# Rendimiento del caché

# Jerarquía de memoria confiable

# Máquinas virtuales

# Memoria virtual