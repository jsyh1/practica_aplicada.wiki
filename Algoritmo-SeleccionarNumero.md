Algoritmo SeleccionarNumero
	
	Definir digitos Como Cadena
	Dimension digitos[4]
	
	Definir usados Como Logico
	Dimension usados[4]
	
	Definir expresion Como Cadena
	Definir indice, i Como Entero
	
	digitos[1] <- "2"
	digitos[2] <- "8"
	digitos[3] <- "9"
	digitos[4] <- "9"
	
	Para i <- 1 Hasta 4 Hacer
		usados[i] <- Falso
	FinPara
	
	expresion <- ""
	
	Escribir "Seleccione un numero:"
	
	Para i <- 1 Hasta 4 Hacer
		
		Si usados[i] = Falso Entonces
			Escribir i, ". ", digitos[i]
		FinSi
		
	FinPara
	
	Leer indice
	
	Si indice >= 1 Y indice <= 4 Entonces
		
		Si usados[indice] = Falso Entonces
			
			expresion <- expresion + digitos[indice]
			usados[indice] <- Verdadero
			
			Escribir "Numero agregado correctamente."
			Escribir "Expresion: ", expresion
			
		SiNo
			
			Escribir "Ese numero ya fue utilizado."
			
		FinSi
		
	SiNo
		
		Escribir "Numero invalido."
		
	FinSi
	
FinAlgoritmo

<img width="451" height="648" alt="image" src="https://github.com/user-attachments/assets/2c894cb8-7290-47a3-9421-c806ec4120b2" />
