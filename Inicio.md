# Parqueadero Inteligente
## Evidencia de la interfaz gráfica
El visualizador del Parqueadero Inteligente muestra en tiempo real el estado de las celdas de estacionamiento. Las celdas ocupadas se identifican con color rojo y las disponibles con color verde.

La interfaz presenta la placa del vehículo, la hora de entrada y el resumen de la capacidad total, las celdas ocupadas y las disponibles. La información se actualiza automáticamente mediante la biblioteca dinámica que consulta el estado generado por el servidor en C++.
<img width="1352" height="623" alt="image" src="https://github.com/user-attachments/assets/19386f95-978c-4298-874c-f916f7663f06" />


## 1. Introducción

El proyecto Parqueadero Inteligente consiste en un sistema que simula la entrada y salida de vehículos mediante placas de identificación. Está desarrollado con C++ y Python, utilizando sockets TCP para la comunicación entre procesos y una biblioteca dinámica para consultar la información del parqueadero.

## 2. Objetivo general

Desarrollar un sistema que permita administrar las celdas de un parqueadero, registrar la hora de entrada de los vehículos y mostrar gráficamente cuáles celdas están ocupadas y cuáles están disponibles.

## 3. Componentes del sistema

### Generador de placas

Desarrollado en C++. Genera placas de prueba y las envía al servidor cada dos segundos mediante un socket TCP.

### Servidor

Desarrollado en C++. Recibe las placas, asigna la primera celda disponible y registra la hora de entrada. Si recibe una placa que ya está estacionada, libera la celda correspondiente.

### Biblioteca dinámica

La biblioteca `parqueadero.dll` permite que Python consulte el estado guardado por el servidor mediante la función `obtener_estado()`.

### Visualizador gráfico

Desarrollado en Python con Tkinter. Presenta la capacidad del parqueadero, las celdas ocupadas y libres, las placas y las horas de entrada. La interfaz consulta el estado periódicamente.

## 4. Tecnologías utilizadas

- C++
- Python
- Winsock y sockets TCP
- Biblioteca dinámica DLL
- Tkinter
- ctypes
- Git y GitHub

## 5. Funcionamiento

1. Se inicia el servidor y se configura la capacidad del parqueadero.
2. El generador se conecta al servidor.
3. El generador envía placas cada dos segundos.
4. El servidor asigna una celda y registra la hora de entrada.
5. Si una placa se repite mientras está estacionada, se libera su celda.
6. El servidor actualiza el archivo `estado_parqueadero.txt`.
7. La biblioteca dinámica permite consultar el estado y el visualizador lo muestra gráficamente.

## 6. Evidencia visual

En esta sección se debe incluir una captura de pantalla de la interfaz gráfica del parqueadero, mostrando las celdas ocupadas y disponibles, las placas y las horas de entrada.

## 7. Repositorio

Código fuente: https://github.com/ArleyBuritica8/ParqueaderoInteligente

## 8. Autoría

Proyecto académico desarrollado como ejercicio de programación en C++, comunicación mediante sockets y visualización de datos con Python.