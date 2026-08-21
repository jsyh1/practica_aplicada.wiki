Algoritmo CargarPuntaje
	
	Definir puntaje, resultado Como Entero
	Definir casillas Como Logico
	Dimension casillas[10]
	Definir i Como Entero
	
	// Puntaje inicial
	puntaje <- 0
	
	// Inicializar casillas
	Para i <- 1 Hasta 10 Hacer
		casillas[i] <- Falso
	FinPara
	
	Escribir "Puntaje actual: ", puntaje
	
	Escribir "Ingrese el numero completado:"
	Leer resultado
	
	Si resultado >= 1 Y resultado <= 10 Entonces
		
		Si casillas[resultado] = Falso Entonces
			
			// Completar la casilla
			casillas[resultado] <- Verdadero
			
			// Aumentar puntaje
			puntaje <- puntaje + 1
			
			Escribir "Numero ", resultado, " completado."
			Escribir "Puntaje actual: ", puntaje
			
		SiNo
			
			Escribir "Ese numero ya fue completado."
			Escribir "Puntaje actual: ", puntaje
			
		FinSi
		
	SiNo
		
		Escribir "El numero debe estar entre 1 y 10."
		
	FinSi
	
FinAlgoritmo

<img width="606" height="640" alt="image" src="https://github.com/user-attachments/assets/3b0fcc27-75a6-4878-9b22-9c8a7a000d98" />
