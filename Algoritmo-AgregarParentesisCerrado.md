Algoritmo AgregarParentesisCerrado
	
	Definir expresion, caracter, ultimo Como Cadena
	Definir abiertos, cerrados, i Como Entero
	
	abiertos <- 0
	cerrados <- 0
	
	Escribir "Ingrese una expresion:"
	Leer expresion
	
	Para i <- 1 Hasta Longitud(expresion) Hacer
		
		caracter <- Subcadena(expresion, i, i)
		
		Si caracter = "(" Entonces
			abiertos <- abiertos + 1
		FinSi
		
		Si caracter = ")" Entonces
			cerrados <- cerrados + 1
		FinSi
		
	FinPara
	
	Si abiertos > cerrados Entonces
		
		ultimo <- Subcadena(expresion, Longitud(expresion), Longitud(expresion))
		
		Si ultimo >= "0" Y ultimo <= "9" Entonces
			
			expresion <- expresion + ")"
			
			Escribir "Parentesis cerrado correctamente."
			
		SiNo
			
			Escribir "El parentesis no puede cerrarse en esta posicion."
			
		FinSi
		
	SiNo
		
		Escribir "No existe un parentesis abierto para cerrar."
		
	FinSi
	
	Escribir "Expresion: ", expresion
	
FinAlgoritmo

<img width="636" height="630" alt="image" src="https://github.com/user-attachments/assets/e22d9871-45d7-4e44-bc42-4ed49fc630a4" />
