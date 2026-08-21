Algoritmo ValidarOperador
	
	Definir expresion, operador Como Cadena
	Definir ultimo Como Cadena
	
	Escribir "Ingrese una expresion:"
	Leer expresion
	
	Escribir "Ingrese un operador:"
	Leer operador
	
	Si Longitud(expresion) = 0 Entonces
		
		Escribir "Debe ingresar un numero antes de un operador."
		
	SiNo
		
		ultimo <- Subcadena(expresion, Longitud(expresion), Longitud(expresion))
		
		Si ultimo = "+" O ultimo = "-" O ultimo = "*" O ultimo = "/" Entonces
			
			Escribir "No se pueden colocar dos operadores seguidos."
			
		SiNo
			
			expresion <- expresion + operador
			
			Escribir "Expresion actual: ", expresion
			
		FinSi
		
	FinSi
	
FinAlgoritmo

<img width="689" height="478" alt="image" src="https://github.com/user-attachments/assets/905e00a0-8b4f-4745-a0bc-4fac8d7e1f0f" />
