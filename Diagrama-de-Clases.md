<img width="1080" height="881" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/1cb9bcbd-a8a2-4685-8aec-543206ac0fa3" />
<img width="1080" height="881" alt="Diagrama sin título-Página-1 drawio" src="https://github.com/user-attachments/assets/404308fe-6ccb-4f1a-9fe1-7b83ebf9807c" />


@startuml

class Jugador {
    - id : int
    - fechaPartida : LocalDate
    - partidas : List<Partida>

    + Jugador(id : int, fechaPartida : LocalDate)
    + getId() : int
    + setId(id : int) : void
    + getFechaPartida() : LocalDate
    + setFechaPartida(fechaPartida : LocalDate) : void
    + getPartidas() : List<Partida>
    + agregarPartida(partida : Partida) : void
}

class Partida {
    - id : int
    - jugador : Jugador
    - fechaPartida : LocalDate
    - tiempoEjecucion : long
    - puntaje : int
    - inicioPartida : long
    - resultados : List<Resultado>

    + Partida(jugador : Jugador, fechaPartida : LocalDate, tiempoEjecucion : long, puntaje : int)
    + Partida(id : int, jugador : Jugador, fechaPartida : LocalDate, tiempoEjecucion : long, puntaje : int)
    + getId() : int
    + setId(id : int) : void
    + getJugador() : Jugador
    + setJugador(jugador : Jugador) : void
    + getFechaPartida() : LocalDate
    + setFechaPartida(fechaPartida : LocalDate) : void
    + getTiempoEjecucion() : long
    + setTiempoEjecucion(tiempoEjecucion : long) : void
    + getPuntaje() : int
    + setPuntaje(puntaje : int) : void
    + getResultados() : List<Resultado>
    + agregarResultado(resultado : Resultado) : void
    + generarFechaPartida() : void
    + iniciarTiempo() : void
    + obtenerTiempoEjecucion() : long
}

class Resultado {
    - id : int
    - partida : Partida
    - resultado : String
    - dato : int

    + Resultado()
    + Resultado(id : int, partida : Partida, resultado : String, dato : int)
    + getId() : int
    + setId(id : int) : void
    + getPartida() : Partida
    + setPartida(partida : Partida) : void
    + getResultado() : String
    + setResultado(resultado : String) : void
    + getDato() : int
    + setDato(dato : int) : void
}

Jugador "1" o-- "0..*" Partida : tiene
Partida "1" o-- "0..*" Resultado : contiene
Resultado "*" --> "1" Partida : pertenece a

@enduml

    + getDato() : int
    + setDato(dato : int) : void
}

interface DAO<T> {
    + crear(objeto : T) : boolean
    + listar() : List<T>
    + buscarPorId(id : int) : T
    + actualizar(objeto : T) : boolean
    + eliminar(id : int) : boolean
}

interface ResultadoDAO {
}

class DaoResultadoImplementado {
    - conexion : Connection

    + DaoResultadoImplementado()

    + crear(objeto : Resultado) : boolean
    + listar() : List<Resultado>
    + buscarPorId(id : int) : Resultado
    + actualizar(objeto : Resultado) : boolean
    + eliminar(id : int) : boolean
}

ResultadoDAO ..|> DAO : extends
DaoResultadoImplementado ..|> ResultadoDAO : implements
DaoResultadoImplementado --> Resultado : utiliza

@enduml