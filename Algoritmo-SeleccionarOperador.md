Algoritmo SeleccionarOperador
	
	Definir opcion Como Entero
	Definir operador Como Cadena
	
	Escribir "Seleccione un operador:"
	Escribir "1. +"
	Escribir "2. -"
	Escribir "3. *"
	Escribir "4. /"
	
	Leer opcion
	
	Segun opcion Hacer
		
		1:
			operador <- "+"
			Escribir "Operador seleccionado: ", operador
			
		2:
			operador <- "-"
			Escribir "Operador seleccionado: ", operador
			
		3:
			operador <- "*"
			Escribir "Operador seleccionado: ", operador
			
		4:
			operador <- "/"
			Escribir "Operador seleccionado: ", operador
			
		De Otro Modo:
			Escribir "Opcion invalida."
			
	FinSegun
	
FinAlgoritmo

<img width="879" height="434" alt="image" src="https://github.com/user-attachments/assets/4a46376a-4e94-45a4-932c-560e42ab3043" />
