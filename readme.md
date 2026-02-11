# SISTEMA PARA GESTIONAR NOTAAS

## DESCRIPCIÓN

Este proyecto es un programa que permite gestionar las calificaciones de un grupo de estudiantes desde la consola.

El sistema permite:

- Ver las notas registradas.
- Modificar una nota existente.
- Agregar nuevas notas.
- Crear una nueva lista de notas.
- Obtener un resumen estadístico (promedio, aprobados y reprobados).

Está diseñado como práctica para el manejo de:

- Listas
- Funciones
- Ciclos `for`
- Condicionales
- Validación de datos
- Estructura `match-case` (Python 3.10+)


## REQUISITOS

- Python 3.10 o superior (usa `match-case`).

Para verificar tu versión:


python --version


## COMO EJECUTAR EL PROGRAMA

1. Guarda el archivo con un nombre.


2. Ejecuta el programa desde la terminal.


3. Sigue las instrucciones del menú en pantalla.


## ESTRUCTURA DEL PROGRAMA

### `ver_notas(notas)`

Muestra en pantalla todas las notas almacenadas junto con su índice (número de estudiante).

### `modificar_notas(notas)`

Permite:

1. Modificar una nota existente validando:
   - Que el índice exista.
   - Que la nueva nota esté entre 1.0 y 5.0.
2. Agregar nuevas notas a la lista.

###  `resumen_notas(notas)`

Calcula y muestra:

- Número de estudiantes aprobados (nota ≥ 3.0)
- Número de estudiantes reprobados
- Promedio del grupo
- Porcentaje de aprobados
- Porcentaje de reprobados

###  `crear_lista()`

 Sepuede crear una nueva lista de notas desde cero, validando que cada nota esté entre 1.0 y 5.0.

Devuelve la nueva lista creada.

##  FUNCIONAMIENTO GENERAL

El programa inicia con una lista de notas predefinida:

    python
notas = [1.6, 3.5, 2.5, 4.0, 5.0]

Luego se ejecuta un menú interactivo dentro de un ciclo `while`, que permite al usuario seleccionar diferentes opciones hasta que decida salir.

##  REGLAS DEL SISTEMA

- Las notas deben estar entre **1.0 y 5.0**.
- Se considera aprobado con nota **mayor o igual a 3.0**.
- Se validan índices para evitar errores.
- Se valida que no se ingresen notas fuera del rango permitido.


## OBJETIVO DEL PROYECTO

Este proyecto tiene como finalidad practicar:

- Manipulación de listas
- Validación de datos
- Estructuras de control
- Funciones
- Cálculos matemáticos básicos
- Programación estructurada

