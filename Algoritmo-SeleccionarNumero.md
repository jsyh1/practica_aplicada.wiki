Algoritmo SeleccionarNumero
	
	Definir numero Como Entero
	Definir valido Como Logico
	
	valido <- Falso
	
	Mientras NO valido Hacer
		
		Escribir "Ingrese un numero entre 1 y 10:"
		Leer numero
		
		Si numero >= 1 Y numero <= 10 Entonces
			
			valido <- Verdadero
			
			Escribir "Numero seleccionado correctamente: ", numero
			
		SiNo
			
			Escribir "Error: el numero ", numero, " no es valido."
			Escribir "Solo se permiten valores entre 1 y 10."
			
		FinSi
		
	FinMientras
	
FinAlgoritmo

<img width="537" height="498" alt="image" src="https://github.com/user-attachments/assets/049e88c3-de0c-4681-8039-1a3dde44af31" />
