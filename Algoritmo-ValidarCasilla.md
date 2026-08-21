Algoritmo ValidarCasilla
	
	Definir casillas Como Logico
	Dimension casillas[10]
	
	Definir resultado, i Como Entero
	
	Para i <- 1 Hasta 10 Hacer
		casillas[i] <- Falso
	FinPara
	
	Escribir "Ingrese el resultado:"
	Leer resultado
	
	Si resultado >= 1 Y resultado <= 10 Entonces
		
		Si casillas[resultado] = Falso Entonces
			
			casillas[resultado] <- Verdadero
			
			Escribir "Casilla ", resultado, " completada."
			
		SiNo
			
			Escribir "La casilla ya fue completada."
			
		FinSi
		
	SiNo
		
		Escribir "El resultado debe estar entre 1 y 10."
		
	FinSi
	
FinAlgoritmo

<img width="849" height="621" alt="image" src="https://github.com/user-attachments/assets/01da3fe5-f03f-41da-9e20-a97133e82a39" />
