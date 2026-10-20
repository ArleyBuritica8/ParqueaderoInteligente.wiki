# Ejecución del sistema

## 1. Requisitos previos

Para ejecutar el Parqueadero Inteligente se necesita:

- Sistema operativo Windows.
- Compilador G++ compatible con C++.
- Python 3 instalado.
- Biblioteca Tkinter para la interfaz gráfica.
- Biblioteca Winsock, incluida en Windows, para la comunicación mediante sockets.

## 2. Compilar el servidor

Desde la carpeta raíz del proyecto, ejecutar:

```bash
g++ src/servidor.cpp src/parqueadero.cpp src/celda.cpp -o servidor.exe -lws2_32
```

## 3. Compilar el generador de placas

Ejecutar:

```bash
g++ src/generador.cpp -o generador.exe -lws2_32
```

## 4. Compilar la biblioteca dinámica

Ejecutar:

```bash
g++ -shared -static -o parqueadero.dll Biblioteca/estado_api.cpp
```

La biblioteca dinámica permite que el visualizador de Python consulte el estado almacenado por el servidor.

## 5. Iniciar el sistema

Abrir tres terminales independientes en la carpeta raíz del proyecto.

**Terminal 1: visualizador gráfico**

```bash
python visualizador/visualizador.py
```

**Terminal 2: servidor**

```powershell
.\servidor.exe
```

Introducir la capacidad del parqueadero cuando el programa la solicite.

**Terminal 3: generador de placas**

```powershell
.\generador.exe
```

## 6. Funcionamiento

El generador envía placas al servidor mediante un socket TCP. El servidor asigna cada vehículo a la primera celda disponible y registra la hora de entrada.

Cuando recibe una placa que ya se encuentra estacionada, libera la celda correspondiente. Después de cada operación, guarda el estado actualizado para que el visualizador pueda consultarlo mediante la biblioteca dinámica.

La interfaz gráfica actualiza automáticamente la información y diferencia las celdas ocupadas de las disponibles mediante colores.

## 7. Resultado esperado

Al ejecutar los tres componentes correctamente, se puede observar:

- Capacidad total del parqueadero.
- Cantidad de celdas ocupadas y disponibles.
- Placa asociada a cada celda ocupada.
- Hora de entrada del vehículo.
- Liberación de una celda cuando se recibe nuevamente su placa.

## 8. Consideraciones

- El servidor debe iniciarse antes que el generador.
- El visualizador debe ejecutarse desde la carpeta raíz del proyecto para localizar correctamente la biblioteca dinámica.
- Los tres componentes deben permanecer ejecutándose durante la prueba.
- Los comandos de compilación deben ejecutarse desde la carpeta