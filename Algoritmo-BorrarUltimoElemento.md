Algoritmo BorrarUltimoElemento
	
	Definir expresion Como Cadena
	
	Escribir "Ingrese la expresion:"
	Leer expresion
	
	Si Longitud(expresion) > 0 Entonces
		
		expresion <- Subcadena(expresion, 1, Longitud(expresion) - 1)
		
		Escribir "Ultimo elemento eliminado."
		
	SiNo
		
		Escribir "No hay elementos para borrar."
		
	FinSi
	
	Escribir "Expresion actual: ", expresion
	
FinAlgoritmo

<img width="691" height="496" alt="image" src="https://github.com/user-attachments/assets/7831d8ed-405c-477a-a005-27b50d4fde2a" />
