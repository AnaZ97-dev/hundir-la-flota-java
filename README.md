# Hundir la Flota (Java)

Proyecto de programación en Java que implementa una versión simplificada del clásico juego **Hundir la Flota**. El jugador debe hundir todos los barcos del ordenador en un número limitado de intentos.

## 🛠️ Tecnologías y Herramientas
*   **Lenguaje:** Java (JDK 17)
*   **IDE:** Apache NetBeans
*   **Entorno:** Consola de texto

## 🎯 Funcionalidades y Conceptos Aplicados
*   **Tablero 10x10:** Representación del tablero con matrices (`char[][]` o `String[][]`).
*   **Tipos de barcos:** Lancha (L), Buque (B), Acorazado (Z) y Portaaviones (P).
*   **Colocación aleatoria:** Uso de `Math.random()` para posicionar los barcos sin solaparse.
*   **Sistema de disparos:** El usuario introduce coordenadas (fila y columna) y el programa responde con "Tocado", "Agua" o "Hundido".
*   **Niveles de dificultad:** Fácil, Medio, Difícil y Personalizado (con diferente número de barcos e intentos).
*   **Funciones:** Uso de métodos para estructurar el código (crear_tablero, insertar_barco, disparo, mostrar_tablero, etc.).
*   **Manejo de errores:** Validación de entradas del usuario (coordenadas fuera del tablero, etc.).

## 🚀 Cómo ejecutar el proyecto
1. Abre el proyecto en Apache NetBeans.
2. Ejecuta la clase principal (`Main` o la que corresponda).
3. Selecciona el nivel de dificultad y empieza a disparar introduciendo las coordenadas.

---------------------------------------------------------------------------------------

# Battleship (Java)

Java programming project that implements a simplified version of the classic **Battleship** game. The player must sink all of the computer's ships within a limited number of attempts.

## 🛠️ Technologies and Tools
*   **Language:** Java (JDK 17)
*   **IDE:** Apache NetBeans
*   **Environment:** Text console

## 🎯 Features and Applied Concepts
*   **10x10 Board:** Board representation using 2D arrays (`char[][]` or `String[][]`).
*   **Ship Types:** Patrol Boat (L), Cruiser (B), Battleship (Z), and Aircraft Carrier (P).
*   **Random Placement:** Use of `Math.random()` to position ships without overlapping.
*   **Firing System:** The user enters coordinates (row and column) and the program responds with "Hit", "Miss", or "Sunk".
*   **Difficulty Levels:** Easy, Medium, Hard, and Custom (with different numbers of ships and attempts).
*   **Functions:** Use of methods to structure the code (`crear_tablero`, `insertar_barco`, `disparo`, `mostrar_tablero`, etc.).
*   **Error Handling:** Input validation for user entries (out-of-bounds coordinates, etc.).

## 🚀 How to Run the Project
1. Open the project in Apache NetBeans.
2. Run the main class (`Main` or the corresponding entry point).
3. Select the difficulty level and start firing by entering coordinates.
