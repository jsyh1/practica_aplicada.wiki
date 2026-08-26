@startuml

skinparam componentStyle rectangle
skinparam packageStyle rectangle

package "Aplicación" {
    component "App.java" as App
}

package "Vista" {
    component "juego.fxml" as View
}


package "Controller" {
    component "CalculadoraControler.java" as CalculadoraController
    component "ControladorJuego" as ControladorJuego
}


package "Modelo" {
    component "Modelo del juego" as Model
}


package "Servicios" {
    component "db.java" as DB
}

package "DAO" {
    component "DaoScoreImplementado.java"
}


App --> Vista: carga FXML

Vista --> CalculadoraController : eventos FXML

CalculadoraController --> ControladorJuego : coordina lógica

ControladorJuego --> Model : utiliza

Model --> DAO : gestiona puntuación

DAO --> DB : acceso a datos

@enduml