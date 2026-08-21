Algoritmo AgregarParentesisAbierto
	
	Definir expresion, ultimo Como Cadena
	
	Escribir "Ingrese la expresion:"
	Leer expresion
	
	Si Longitud(expresion) = 0 Entonces
		
		expresion <- "("
		Escribir "Parentesis agregado."
		
	SiNo
		
		ultimo <- Subcadena(expresion, Longitud(expresion), Longitud(expresion))
		
		Si ultimo = "+" O ultimo = "-" O ultimo = "*" O ultimo = "/" O ultimo = "(" Entonces
			
			expresion <- expresion + "("
			
			Escribir "Parentesis agregado."
			
		SiNo
			
			Escribir "No se puede abrir un parentesis en esta posicion."
			
		FinSi
		
	FinSi
	
	Escribir "Expresion: ", expresion
	
FinAlgoritmo


<img width="686" height="438" alt="image" src="https://github.com/user-attachments/assets/313c7b41-9c5d-41de-beb2-aad552e964ab" />
