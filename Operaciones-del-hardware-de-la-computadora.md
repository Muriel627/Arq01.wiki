# Qué es el lenguaje ensamblador MIPS

El lenguaje MIPS (Microprocessor without Interlocked Pipeline Stages) es un tipo de lenguaje ensamblador que se utilzia para programar microprocesadores de la arquitectura MIPS. La arquitectura MIPS es una arquitectura RISC (Reduced Instruction Set Computing), lo que significa que utiliza un conjunto reducido de instrucciones simples para mejorar el rendimiento y la eficiencia.

## Características de MIPS

1. Arquitectura RISC: La arquitectura MIPS sigue el diseño RISC, lo que significa que tiene un conjunto reducido de instrucciones. Estas instrucciones son todas del mismo tamaño (32 bits) y son relativamente simples, lo que permite una ejecución más rápida y eficiente.

2. Formato de instrucciones: Las instrucciones en MIPS se dividen en tres formatos principales:

- R-type (Register): Utilizado para operaciones aritméticas y lógicas.
- I-type (Immediate): Utilizado para operaciones con valores inmediatos y operaciones de carga/almacenamiento.
- J-type (Jump): Utilizado para instrucciones de salto.

3. Conjunto de registros: MIPS tiene 32 registros generales (de $0 a $31), cada uno de 32 bits. También tiene registros especiales como el contador de programas (PC) y los registros de estado.

4. Instrucciones de memoria: La arquitectura MIPS utiliza instrucciones de carga y almacenamiento para mover datos entre la memoria y los registros. Por ejemplo, `lw` (load word) y `sw` (store word).
5. Instrucciones de control de flujo: Incluyen instrucciones de salto y de bifurcación como `j` (jump), `jr` (jump register), `beq` (branch if equal), y `bne` (branch if not equal).
6. Pipeline: MIPS utiliza un pipeline de cinco etapas para ejecutar instrucciones. Estas etapas son: Fetch, Decode, Execute, Memory y Write Back.

## Ejemplo1

```asm
.data
    num1: .word 5    # Define un dato numérico 1
    num2: .word 10   # Define un dato numérico 2
    result: .word 0  # Espacio para almacenar el resultado

.text
main:
    lw $t0, num1     # Carga num1 en el registro $t0
    lw $t1, num2     # Carga num2 en el registro $t1
    add $t2, $t0, $t1 # Suma $t0 y $t1, guarda el resultado en $t2
    sw $t2, result   # Almacena el resultado en la variable result

    # Termina el programa
    li $v0, 10       # Código de salida
    syscall          # Llamada al sistema para terminar el programa
```

# Operandos


<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=es-PE style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr;border-width:100%'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:6.825in'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:6.825in'>

<div style='direction:ltr'>


Nombre | Ejemplo | Comentarios
-- | -- | --
32 registros | $s0-$s7, $t0-$t9,   $zero, $a0-$a3,    $v0-$v1, $gp, $fp,   $sp, $ra, $at | La data debe ir en   registros, registros $zero siempre son iguales a 0, y los registros$at son   reservados por el ensamblador para manejar grandes constantes.
2^30 palabras de   memoria | Memoria[0],   memoria[4], memoria[4293983] | Se accede mediante   instrucciones de transferencia de datos. MIPS usa direcciones de bytes, por   ende, una palabra (16 bits) difiere por 4 bits. La memoria contiene   estructura de datos, arreglos, etc.



</div>

</div>

</div>

</div>

<!--EndFragment-->
</body>

</html>

Claro, vamos a hablar sobre los diferentes registros en la arquitectura MIPS y sus usos específicos. La arquitectura MIPS (Microprocessor without Interlocked Pipeline Stages) utiliza registros para almacenar datos temporales, direcciones y resultados de operaciones.

### Registros de Propósito General

1. **$s0 - $s7 (Saved Registers)**:
   - **Uso**: Almacenan valores que deben ser preservados a través de llamadas a funciones. 
   - **Propósito**: Los compiladores usan estos registros para variables que deben persistir entre múltiples invocaciones de funciones.

2. **$t0 - $t9 (Temporary Registers)**:
   - **Uso**: Almacenan valores temporales.
   - **Propósito**: Los compiladores usan estos registros para valores que solo se necesitan temporalmente y no necesitan ser preservados entre llamadas a funciones.

### Registros Especiales

3. **$zero**:
   - **Uso**: Siempre contiene el valor 0.
   - **Propósito**: Se utiliza para operaciones donde se requiere un 0 constante, como en comparaciones y asignaciones.

4. **$a0 - $a3 (Argument Registers)**:
   - **Uso**: Almacenan los primeros cuatro argumentos de una función.
   - **Propósito**: Facilitan el paso de argumentos a funciones.

5. **$v0 - $v1 (Value Registers)**:
   - **Uso**: Almacenan los valores de retorno de funciones.
   - **Propósito**: Se utilizan para devolver resultados de funciones.

6. **$gp (Global Pointer)**:
   - **Uso**: Apunta a la mitad de la sección de datos estáticos.
   - **Propósito**: Facilita el acceso a variables globales.

7. **$fp (Frame Pointer)**:
   - **Uso**: Apunta al comienzo del marco de la pila de la función actual.
   - **Propósito**: Facilita el acceso a variables locales y argumentos en la pila, especialmente cuando se utiliza un marco de pila variable.

8. **$sp (Stack Pointer)**:
   - **Uso**: Apunta al tope de la pila.
   - **Propósito**: Se utiliza para manejar la pila en la gestión de llamadas a funciones y almacenamiento temporal.

9. **$ra (Return Address)**:
   - **Uso**: Almacena la dirección de retorno para funciones.
   - **Propósito**: Facilita el control del flujo del programa al almacenar la dirección de retorno de una llamada a función.

10. **$at (Assembler Temporary)**:
   - **Uso**: Usado internamente por el ensamblador.
   - **Propósito**: No debe ser usado por el programador; el ensamblador lo usa para macros y pseudoinstrucciones.

### Ejemplo de Uso de Registros en MIPS

A continuación, un ejemplo de cómo se utilizan estos registros en un programa simple en MIPS que suma dos números:

```assembly
.data
num1: .word 5
num2: .word 10
result: .word 0

.text
main:
    lw $t0, num1      # Cargar num1 en $t0
    lw $t1, num2      # Cargar num2 en $t1
    add $t2, $t0, $t1 # Sumar $t0 y $t1, resultado en $t2
    sw $t2, result    # Guardar el resultado en la memoria
    
    li $v0, 10        # Llamada al servicio de salida
    syscall
```

En este ejemplo:

- **$t0 y $t1** se usan para cargar los valores de `num1` y `num2`.
- **$t2** se usa para almacenar el resultado de la suma.
- **$v0** se usa para realizar la llamada al sistema de salida.

### Conclusión

El uso adecuado de los registros en MIPS es crucial para escribir programas eficientes y mantener la convención de llamada adecuada. Los registros de propósito general permiten una gestión eficaz de datos y direcciones, mientras que los registros especiales facilitan tareas específicas del sistema y la gestión de llamadas a funciones.

# Lenguanje ensamblador MIPS

**Nota:** En la instrucción lw $s1, 20($s2), cuando un registro está en paréntesis, significa que se está utilizando la dirección contenida en ese registro más un desplazamiento constante (en este caso, 20) para formar una dirección efectiva de memoria. Luego, el valor almacenado en esa dirección de memoria se carga en el registro de destino ($s1). La misma analogía es para el store word.

**Nota:** En la instrucción beq $s1, $s2, 25, si los valores en los registros $s1 y $s2 son iguales, el flujo del programa salta a una nueva dirección calculada como PC + 4 + (25 * 4). Este desplazamiento se suma a la dirección de la instrucción siguiente a beq, y el salto se efectúa si la condición se cumple.

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/f0c63984-eef9-43fd-b8e7-02bf47739bf7)

## Ejemplo

Tenemos esta ecuación: `f=(g+h)-(i+j)` y queremos pasarlo a lenguaje ensamblador, para este ejemplo es recomendable utilizar variables temporales (t0) para almacenar `g+h` y `i+j` para luego restarlas.

```asm
add t0, g, h # variable temporal t0 que contiene g+h
add t1, i, j # variable temporal t1 que contiene i+j
sub f, to, t1 # f sería la resta de t0-t1 
```

Lenguaje MIPS

```asm
add $t0, $s1, $s2
add $t1, $s3, $s4
sub $s0, $t0, $t1
```

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/192c934c-5db2-46a7-9822-cffd87f747ad)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/7231caec-3b6b-457b-9fd7-9e390cead293)

# Instrucciones para hacer decisiones

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/89a7c173-5233-4852-b3da-e799bd154561)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/7463fa37-9d05-4511-baa3-23044703ec23)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/76b1e348-15b7-47df-8a43-f1a6107aaa5d)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/196ebf5a-254b-4348-8b88-c61299358ad4)

# Usando más registros

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/5494b07a-4ed1-4ac0-a673-e3a4307492de)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/ac274942-3712-4c51-81c8-6dfe2d2a6c0b)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/96f17994-b878-43c8-8f88-14b5012334bb)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/cbb51863-072e-45c7-a7cf-0215ea15b1e9)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/bb028670-4aaf-4920-88ae-211ff53f5692)

# Compilando Strings

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/457ba10d-018d-41fc-b4c8-6498f660630e)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/227d05d4-eadc-49dd-9230-e7206034ccc4)

![imagen](https://github.com/Muriel627/1ELE01/assets/160170203/5bfd7d15-a370-4b3b-9f4b-565b0161ddbb)
