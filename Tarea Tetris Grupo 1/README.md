# Arquitectura y Análisis de Requisitos - Juego Tetris

**Materia:** Validación y Verificación  
**Grupo 1 - Integrantes:** Dorian Alban, Erick Alpusig, Dennis Morales, Mateo Quisilema  

---

## Enfoque de Priorización: Método MoSCoW

Para el diseño y desarrollo de este proyecto de Tetris, los requerimientos sobre funcionalidad y servicio se han agrupado y priorizado utilizando el método **MoSCoW**. Este enfoque nos permite establecer claramente el alcance del sistema, separando lo que es vital para el funcionamiento del juego de aquello que, aunque importante, representa un valor añadido a la experiencia.

A continuación, se justifica la categorización principal del alcance de nuestro diseño:

### 🔴 1. DEBE TENER (Must Have)
**Justificación:** 
Esta categoría engloba los requisitos críticos, obligatorios e innegociables del sistema. Conforman el núcleo del motor del juego (el Producto Mínimo Viable). Sin la implementación de estos requisitos, el software simplemente no funcionaría, carecería de sentido lógico o no podría ser considerado "Tetris".

**¿Qué incluye en nuestro sistema?**
Son los cimientos de la lógica central y las reglas de la física del juego:
*   **El entorno base:** La creación de la cuadrícula estricta de 10 de ancho por 24 de alto (R2).
*   **Mecánicas de control:** La capacidad del jugador para mover las piezas (tetrominos) a la izquierda, derecha y abajo (R4), así como rotarlas en 90 grados (R5).
*   **Física y restricciones:** La caída lenta de las piezas (gravedad) (R6), evitar que las piezas se salgan del tablero (R7, R8), y evitar que se solapen con bloques ya fijados (R9).
*   **Lógica de victoria/derrota:** El sistema de eliminación de filas completas de 10 bloques (R13), el desplazamiento de los bloques restantes hacia abajo (R14) y la condición de finalización cuando una nueva pieza choca inmediatamente al aparecer (R16).

### 🟡 2. DEBERÍA TENER (Should Have)
**Justificación:**
Son características de alta prioridad y altamente deseables. No son estrictamente necesarias para que la mecánica base funcione (las piezas podrían caer y eliminarse sin esto), pero son fundamentales para proveer un juego completo, desafiante y con una experiencia de usuario (UI) satisfactoria. Si alguno de estos requisitos se omite temporalmente, el producto sigue siendo funcional, pero el valor entregado al jugador disminuye drásticamente.

**¿Qué incluye en nuestro sistema?**
Abarca el sistema de progresión, la gestión del estado de la partida y las mejoras visuales:
*   **Control de flujo:** Poder iniciar (R17), detener (R18) o finalizar explícitamente una partida (R19).
*   **Sistema de progresión y dificultad:** El gestor que lleva la puntuación usando el sistema original de Nintendo (R23), el manejo de múltiples niveles (R22) y el aumento del intervalo de tiempo (velocidad de caída) a medida que el jugador avanza de nivel (R26).
*   **Interfaz y experiencia de usuario (UI):** Asignar colores brillantes aleatorios a las piezas (R20), mostrar la vista previa del próximo tetromino (R27), mostrar la rejilla visible (R31) y un registro estadístico al perder una partida (R29).