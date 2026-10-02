<html>
<body>
<!--StartFragment--><html><head></head><body>
# | Funcionalidad | Responsable | Descripción
-- | -- | -- | --
1 | Almacenar ecuaciones generadas | CalculadoraControler | El controlador almacenará las ecuaciones generadas para posteriormente mostrarlas al usuario.
2 | Contabilizar intentos fallidos | CalculadoraControler | Se llevará un contador de los intentos incorrectos realizados durante la partida.
3 | Habilitar botón Ayuda | CalculadoraControler | Cuando el jugador alcance 20 intentos fallidos, se habilitará el botón de ayuda.
4 | Mostrar ventana de ayuda | CalculadoraControler + ventana | Al seleccionar Ayuda, se abrirá una ventana que mostrará las 10 soluciones disponibles.
5 | Recibir números y operadores | GeneradorEcuaciones | La clase recibirá los cuatro números generados por el juego y los operadores disponibles en CalculadoraControler.
6 | Construir y validar expresiones | GeneradorEcuaciones | Se construirán diferentes expresiones utilizando los números y operadores recibidos.
7 | Calcular expresiones | GeneradorEcuaciones → Operador | Cada expresión construida será enviada a Operador para obtener y validar su resultado.
8 | Almacenar expresiones válidas | GeneradorEcuaciones | Solo se almacenarán las expresiones que sean válidas y produzcan un resultado correspondiente al objetivo buscado.
9 | Generar soluciones del 1 al 10 | GeneradorEcuaciones | El generador buscará una expresión válida para cada resultado comprendido entre 1 y 10.
10 | Mostrar soluciones ordenadas | CalculadoraControler | Las soluciones generadas se organizarán y mostrarán en orden ascendente, desde el resultado 1 hasta el 10.

</body></html><!--EndFragment-->
</body>
</html>