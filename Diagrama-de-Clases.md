<img width="1280" height="1281" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/1cb9bcbd-a8a2-4685-8aec-543206ac0fa3" />


@startuml

class Resultado {
    - id : int
    - resultado : String
    - dato : int

    + Resultado()
    + Resultado(id : int, resultado : String, dato : int)

    + getId() : int
    + setId(id : int) : void

    + getResultado() : String
    + setResultado(resultado : String) : void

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