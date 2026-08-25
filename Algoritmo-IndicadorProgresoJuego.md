Algoritmo IndicadorProgresoJuego
	
	Definir progresoActual, totalActividades Como Entero
	
	// Al iniciar el juego se muestra el indicador de progreso
	progresoActual <- 0
	totalActividades <- 10
	
	Escribir "Progreso: ", progresoActual, "/", totalActividades
	
	// Simulación del avance en las actividades
	Mientras progresoActual < totalActividades Hacer
		
		Escribir "Presione una tecla para completar la siguiente actividad"
		Esperar Tecla
		
		progresoActual <- progresoActual + 1
		
		// Mostrar el avance actual y el total de actividades
		Escribir "Progreso: ", progresoActual, "/", totalActividades
		
	FinMientras
	
FinAlgoritmo

<img width="452" height="625" alt="image" src="https://github.com/user-attachments/assets/7a59c914-83e9-49fc-8f95-e66227d0b53d" />
