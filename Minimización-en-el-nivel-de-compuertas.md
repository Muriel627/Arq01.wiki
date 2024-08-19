# Método del mapa (Karnaugh)

El mapa es un diagrama hecho de cuadrados, cada uno de los cuales representa un minitérmino de la función. Puesto que cualquier función booleana se puede expresar como una suma de minitérminos. El mapa representa un diagrama visual de todas las maneras en que una función se puede expresar en forma estándar. Al reconocer diversos patrones, el usuario podrá escoger el patrón más simple.
Las expresiones simplificadas son generadas por el mapa de dos formas: suma de productos o producto de sumas.
El mapa de karnaugh se agrupa por potencias de `2` lo que significa que puede ser de tamaño `1, 2, 4, 8, 16, etc`. Se puede agrupar horizontalmente, verticalmente o incluso envolviendo alrededor de los bordes del mapa de karnaugh. Es posible que un grupo se superponga con otro para cubrir más unos. Por último, es preferible hacer los grupos más grandes posibles para minimizar la expresión booleana.

## Mapa de dos variables

Se tiene la función `m1 + m2 + m3 = x'y + xy' + xy`

Se puede simplificar de la siguiente manera:

![image](https://github.com/user-attachments/assets/79e90bf1-9744-4c5a-ae09-69f5d035da74)

![image](https://github.com/user-attachments/assets/e5f4eb2b-cdf0-4185-a48e-6458c4031f89)

La respuesta es `x'y + xy' + xy = xy`
# Mapa de tres variables

Se llama mapa de tres variables porque al concatenar una fila con una columna, este forma 3 bits, por ejemplo  `x'y'z = 001`.

![image](https://github.com/user-attachments/assets/8197c2a5-abbf-4a47-8f7e-227b567eaa4f)

Se tiene la función `m5 + m7 = xy'z + xyz`

La respuesta es `= xz(y' + y) = xz`

Otro ejemplo: Simplificar la función booleana  
![image](https://github.com/user-attachments/assets/93e89e56-643c-4c3c-a0f6-c35d6b22bf0b)

![image](https://github.com/user-attachments/assets/32feaea5-7780-4719-a447-3ce2f03acee6)

![image](https://github.com/user-attachments/assets/0fee861e-44f4-4b48-a93c-d9420afec9f9)

La respuesta es: `xy' + x'y`

Ejemplo 1: `m0 + m2 = x'y'z' + x'yz'`

Respuesta: `x'z'`

Ejemplo 2: `m4 + m6 = xy'z' + xyz'`

Respuesta: `xz'`

Ejemplo 3: 
![image](https://github.com/user-attachments/assets/872f2e5b-23b6-4f91-a807-37ba4e029f15)

![image](https://github.com/user-attachments/assets/a86f7933-66bf-40b5-9a70-de2838e73828)

La respuesta es: `yz + xz'`

Ejemplo 4: `m0 + m2 + m4 + m6 = x'y'z' + x'yz' + xy'z' + xyz'`

Respuesta: `z'`

# Mapa de cuatro variables

El minitérmino correspondiente a cada cuadrado se obtiene de la concatenación del número de fila con el númer de columna. Por ejemplo, los números de la tercera fila (11) y la segunda fila (01) dan al concatenarse, el número binario `1101` que es equivalente al `13` en decimal. Nota: `16` cuadrados adyacentes representan la función `1`. Esto se cumple en cualquier mapa de karnaugh.

![image](https://github.com/user-attachments/assets/d70588be-6e27-41e7-903b-940fa05ce89c)

Ejemplo 1: 
![image](https://github.com/user-attachments/assets/2a86098a-78b9-40c9-889f-b0ec3981b63b)

![image](https://github.com/user-attachments/assets/a848b7b7-e907-4efe-8bc5-19c4398b6d78)

Respuesta: `y' + w'z' + xz'`

Ejemplo 2: 
![image](https://github.com/user-attachments/assets/793f58fb-c1f2-4d7a-8d52-8cafd3058c51)

![image](https://github.com/user-attachments/assets/39af6de5-89d6-4f52-9494-a7b093606692)

Respuesta: `BD' + B'C' + A'CD'`

Ejemplo 3: 
![image](https://github.com/user-attachments/assets/549edef5-6199-475c-b026-d3ac960893e2)

![image](https://github.com/user-attachments/assets/447f39c9-d662-45bd-b974-c311ed0bb810)

Respuesta: `AD + B'C + CD + AB'`

# Implementación con NAND y NOR

Muchos circuitos digitales se construyen con compuertas NAND y NOR en lugar de con compuertas AND y OR. Las primeras son más fáciles de fabricar con componentes electrónicos y son las compuertas básicas empleadas en todas las familias de lógica de CI digitales. Se han desarrollado reglas y procedimientos para convertir funciones booleanas expresadas en términos de AND, OR  y NOT en diagramas lógicos NAND y NOR equivalentes.

## Circuitos NAND

Compuerta universal porque cualquier sistema digital puede implementarse con ella. Basta con demostrar que las operaciones lógicas AND, OR y complemento se pueden obtener exclusivamente con compuertas NAND. A continuación se presenta el circuito NAND y NOR.

![image](https://github.com/user-attachments/assets/601e05b4-626b-4ba6-b778-a7f037903083)

A continuación se presenta el circuito AND usando compuerta NAND y NOT

![image](https://github.com/user-attachments/assets/7d766f5b-4acd-457e-acf7-006299cf5367)

A continuación se presenta el circuito OR usando compuerta NAND y NOT

![image](https://github.com/user-attachments/assets/ad851680-3165-4ea9-aae2-e36ce6743bee)

### Implementación

Implementar de todas la maneras posibles la siguiente expresión: `F = AB + CD`

Respuesta:

![image](https://github.com/user-attachments/assets/6ad8fd77-868a-4c6e-ac7b-3decb6673683)

## Circuitos NOR

Circuito OR usando compuertas NOR

![image](https://github.com/user-attachments/assets/4e538795-0b83-4216-8886-1f87662d2ae0)

Circuito AND usando compuertas NOR

![image](https://github.com/user-attachments/assets/f4ec7901-d298-48ad-9399-f2290137eacf)

### Implementación

![image](https://github.com/user-attachments/assets/2cbcd41c-4c13-4e01-ad24-615c1e396400)

# Función OR exclusivo

# Lenguaje de descripción de hardware (HDL)