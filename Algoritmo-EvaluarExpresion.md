Algoritmo EvaluarExpresion
	
	Definir numero1, numero2, resultado Como Real
	Definir operador Como Cadena
	Definir errorEvaluacion Como Logico
	
	errorEvaluacion <- Falso
	
	Escribir "Ingrese el primer numero:"
	Leer numero1
	
	Escribir "Ingrese el operador (+, -, *, /):"
	Leer operador
	
	Escribir "Ingrese el segundo numero:"
	Leer numero2
	
	// Validar operador
	Si operador <> "+" Y operador <> "-" Y operador <> "*" Y operador <> "/" Entonces
		
		errorEvaluacion <- Verdadero
		Escribir "Error de evaluacion: operador invalido."
		
	FinSi
	
	// Validar division entre cero
	Si operador = "/" Y numero2 = 0 Entonces
		
		errorEvaluacion <- Verdadero
		Escribir "Error de evaluacion: no se puede dividir entre cero."
		
	FinSi
	
	// Evaluar expresion solo si no hay errores
	Si errorEvaluacion = Falso Entonces
		
		Segun operador Hacer
			
			"+":
				resultado <- numero1 + numero2
				
			"-":
				resultado <- numero1 - numero2
				
			"*":
				resultado <- numero1 * numero2
				
			"/":
				resultado <- numero1 / numero2
				
		FinSegun
		
		Escribir "Resultado de la expresion: ", resultado
		
	FinSi
	
FinAlgoritmo

<img width="719" height="641" alt="image" src="https://github.com/user-attachments/assets/99abcf79-f00e-4b63-a490-431cc5faeafa" />
