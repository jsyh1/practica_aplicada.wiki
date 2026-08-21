# Pseudocódigo - Controlador del Juego

```pseint
Algoritmo ControladorJuego 
	
	Definir digitos Como Cadena
	Dimensionar digitos(4)
	Definir usados Como Lógico
	Dimensionar usados(4)
	Definir casillas Como Lógico
	Dimensionar casillas(10)
	Definir expresion Como Cadena
	Definir opcion, indice, resultado, i Como Entero
	Definir terminado Como Lógico
	
	// Digitos del reto
	digitos[1] <- '2'
	digitos[2] <- '8'
	digitos[3] <- '9'
	digitos[4] <- '9'
	
	expresion <- ''
	terminado <- Falso
	
	Mientras terminado=Falso Hacer
		
		Escribir ''
		Escribir 'Expresion: ', expresion
		Escribir '1. Agregar digito'
		Escribir '2. Agregar operador'
		Escribir '3. Validar resultado'
		Escribir '4. Borrar'
		Escribir '5. Reiniciar'
		Escribir '6. Salir'
		
		Leer opcion
		
		Según opcion Hacer
			
			1:
				Escribir 'Digitos:'
				
				Para i<-1 Hasta 4 Hacer
					Si usados[i]=Falso Entonces
						Escribir i, '. ', digitos[i]
					FinSi
				FinPara
				
				Leer indice
				
				Si indice>=1 Y indice<=4 Entonces
					Si usados[indice]=Falso Entonces
						expresion <- expresion+digitos[indice]
						usados[indice] <- Verdadero
					SiNo
						Escribir 'Ese digito ya fue utilizado.'
					FinSi
				SiNo
					Escribir 'Digito invalido.'
				FinSi
				
			2:
				Escribir 'Ingrese operador (+, -, *, /, (, )):'
				Leer operador
				expresion <- expresion+operador
				
			3:
				Escribir 'Ingrese el resultado de ', expresion
				Leer resultado
				
				Si resultado>=1 Y resultado<=10 Entonces
					Si casillas[resultado]=Falso Entonces
						casillas[resultado] <- Verdadero
						Escribir 'Casilla ', resultado, ' completada.'
						
						expresion <- ''
						
						Para i<-1 Hasta 4 Hacer
							usados[i] <- Falso
						FinPara
						
					SiNo
						Escribir 'Esa casilla ya esta completada.'
					FinSi
				SiNo
					Escribir 'El resultado debe estar entre 1 y 10.'
				FinSi
				
			4:
				Si Longitud(expresion)>0 Entonces
					expresion <- Subcadena(expresion,1,Longitud(expresion)-1)
				FinSi
				
			5:
				expresion <- ''
				
				Para i<-1 Hasta 4 Hacer
					usados[i] <- Falso
				FinPara
				
				Para i<-1 Hasta 10 Hacer
					casillas[i] <- Falso
				FinPara
				
				Escribir 'Juego reiniciado.'
				
			6:
				terminado <- Verdadero
				
			De Otro Modo:
				Escribir 'Opcion invalida.'
				
		FinSegún
		
	FinMientras
	
FinAlgoritmo
```
