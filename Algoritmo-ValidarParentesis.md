Algoritmo ValidarParentesis
	
	Definir expresion, caracter Como Cadena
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
		
		Escribir "Existe un parentesis abierto disponible."
		
	SiNo
		
		Escribir "No existe un parentesis abierto disponible."
		
	FinSi
	
FinAlgoritmo

<img width="397" height="503" alt="image" src="https://github.com/user-attachments/assets/db671804-ea37-45f5-ba0f-83be6bacf6fe" />
