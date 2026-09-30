# Especificación de Diseño de Interfaz Gráfica

---

## 1. Introducción

### 1.1 Propósito

Este documento especifica el diseño de la interfaz gráfica de usuario (GUI) de la aplicación All Ten, presentando cada componente visual junto con la justificación de las decisiones de diseño adoptadas. El objetivo es dejar registro formal de por qué la interfaz se construyó de esta manera, sirviendo como referencia para el equipo de desarrollo y como evidencia de trazabilidad de diseño para la evaluación del curso.

### 1.2 Alcance

La especificación cubre la pantalla principal de juego ("Reto de hoy"), incluyendo la cuadrícula de resultados, la barra de expresión, el teclado numérico y de operadores, y el botón de verificación. No cubre pantallas de administración, autenticación ni configuración, que se documentarán por separado si aplica.

### 1.3 Definiciones y siglas

- **GUI:** Graphical User Interface (Interfaz Gráfica de Usuario).
- **CTA:** Call To Action (llamado a la acción).
- **Reto:** conjunto de cuatro números y diez resultados objetivo (1 a 10) a resolver en una ronda.

---

## 2. Vista general de la interfaz

<img width="590" height="820" alt="image" src="https://github.com/user-attachments/assets/16b0ea34-cd02-418a-9f36-5f9a5a18c274" />

### Interfaz con el menú desplegado
<img width="590" height="820" alt="image" src="https://github.com/user-attachments/assets/ee43708e-4bdd-4dc9-ae55-7513beace6ef" />

### Interfaz de Consulta de partidas
<img width="600" height="825" alt="image" src="https://github.com/user-attachments/assets/3f2adbdb-d16b-4254-96c3-4786907be3bb" />

### Interfaz Regla de juego
<img width="600" height="825" alt="image" src="https://github.com/user-attachments/assets/3a0637c4-cbb0-48bf-9460-31f25ec5c22e" />


---

## 3. Consideraciones y justificación de diseño

### 3.1 Codificación por color

Se utiliza el color como principal canal de retroalimentación de estado: el verde con código HEX #057210 comunica "resuelto" y el morado con código HEX #867CA3 "pendiente", para los botones numéricos se usa el color con código #4F378A el cual es parecido al que se usa en las casillas “pendientes” para asociar visualmente los dígitos disponibles con las casillas aún no resueltas. Esta decisión reduce el tiempo de lectura de la pantalla, ya que el usuario identifica su progreso sin necesidad de leer texto.

### 3.2 Jerarquía visual y agrupación de controles

Los controles se agrupan por función mediante color y posición: los dígitos disponibles (#4F378A) se separan de los operadores y utilidades (#2C2C2C), y estos a su vez se separan del botón de confirmación ("Comprobar"), que ocupa el ancho completo de la pantalla para consolidarse como la acción principal. Esta jerarquía evita que el usuario confunda un dato de entrada con una acción sobre la expresión.

### 3.3 Retroalimentación de progreso

El contador "4/10 Resueltos" ubicado bajo el título del reto ofrece una medida cuantitativa de avance, complementando la codificación por color de las casillas y reforzando la motivación del usuario a completar la ronda.

### 3.4 Diseño tipo teclado numérico

El teclado se organiza en filas de cuatro botones cuadrados, imitando la disposición de una calculadora física. Esta convención ya es familiar para la mayoría de usuarios, lo que reduce la curva de aprendizaje de la interfaz.

### 3.5 Consideraciones de usabilidad

- Los botones tienen un tamaño y separación suficientes para el uso táctil (evitar toques accidentales en pantallas pequeñas).
- El contraste entre texto blanco y fondos oscuros/morados cumple con criterios básicos de legibilidad.
- El botón de reinicio (↻) permite al usuario corregir errores sin tener que borrar carácter por carácter.

---

## 4. Especificación de componentes

| Elemento | Descripción funcional | Justificación de diseño |
|---|---|---|
| Encabezado "All ten" | Título de la aplicación en tipografía extra bold usando la fuente Title Hero proporcionada por el propio Figma y de mayor tamaño que el resto del contenido. | Establece identidad de marca y jerarquía visual inmediata: es lo primero que el ojo procesa al abrir la pantalla. |
| Contador "4/10 Resueltos" | Indicador textual de progreso dentro del reto del día. | Da retroalimentación inmediata de avance sin que el usuario tenga que contar manualmente las casillas verdes. |
| Casillas numeradas (1 a 10) | Diez campos de texto, cada uno asociado a un número objetivo (1 a 10), donde el usuario escribe la expresión que lo resuelve. | La cuadrícula 2x5 aprovecha el espacio vertical típico de pantallas móviles y mantiene agrupados los diez retos de una misma ronda. |
| Codificación por color (verde / morado) | Verde indica una casilla ya resuelta; morado (violeta) indica una casilla pendiente. | Permite reconocer el estado de cada casilla de un vistazo, sin leer texto, reduciendo la carga cognitiva y agilizando la revisión del progreso. |
| Barra de expresión actual (franja oscura) | Muestra en tiempo real la expresión que el usuario está construyendo con el teclado (ej. "9-2"). | Se separa visualmente de la cuadrícula de resultados para que el usuario distinga entre "lo que ya resolvió" y "lo que está construyendo ahora". |
| Teclado numérico (2, 8, 6, 9) | Cuatro botones con los dígitos asignados en la ronda actual, en color morado (mismo tono que las casillas pendientes). | El color morado compartido con las casillas pendientes refuerza visualmente que estos son los "datos disponibles" con los que se debe resolver el reto. |
| Botones de operadores y utilidades | Paréntesis "(" ")", borrar "⌫", reiniciar "↻", suma, resta y multiplicación "X", en gris oscuro. | El gris oscuro los diferencia claramente de los números morados: separa "acciones sobre la expresión" de "datos disponibles", evitando confusión al tacto. |
| Botón "Comprobar" | Botón de ancho completo ubicado al final del teclado. | Su tamaño y posición lo consolidan como la acción principal (call to action) de la pantalla, evitando que se confunda con un botón más del teclado. |

---

## 5. Conclusiones

El diseño de la interfaz de All Ten prioriza la retroalimentación visual inmediata (color y contador de progreso) y la separación clara entre datos de entrada y acciones, siguiendo patrones ya familiares para el usuario (teclado tipo calculadora). Estas decisiones buscan minimizar la carga cognitiva y los errores de interacción durante la resolución del reto diario.
