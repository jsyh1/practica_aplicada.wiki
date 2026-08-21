Algoritmo CalcularResultado
	
	Definir numero1, numero2, resultado Como Real
	Definir operador Como Cadena
	
	Escribir "Ingrese el primer numero:"
	Leer numero1
	
	Escribir "Ingrese el operador (+, -, *, /):"
	Leer operador
	
	Escribir "Ingrese el segundo numero:"
	Leer numero2
	
	Segun operador Hacer
		
		"+":
			resultado <- numero1 + numero2
			
		"-":
			resultado <- numero1 - numero2
			
		"*":
			resultado <- numero1 * numero2
			
		"/":
			
			Si numero2 <> 0 Entonces
				
				resultado <- numero1 / numero2
				
			SiNo
				
				Escribir "Error: No se puede dividir entre cero."
				
			FinSi
			
		De Otro Modo:
			
			Escribir "Operador invalido."
			
	FinSegun
	
	Si operador = "+" O operador = "-" O operador = "*" Entonces
		
		Escribir "Resultado: ", resultado
		
		Si operador = "/" Y numero2 <> 0 Entonces
			
			Escribir "Resultado: ", resultado
			
		FinSi
	FinSi
	
FinAlgoritmo

<img width="840" height="527" alt="image" src="https://github.com/user-attachments/assets/671c52b5-f3d8-466c-819c-99155a6c86c4" />
