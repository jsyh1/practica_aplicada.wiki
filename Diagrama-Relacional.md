<img width="505" height="240" alt="image" src="https://github.com/user-attachments/assets/b66c566d-0aa3-40fb-8c21-0a99d6fbce65" />



codigo
[Ten.sql](https://github.com/user-attachments/files/32291109/Ten.sql)
package co.edu.poli.modelo;

import java.time.LocalDateTime;

/**
 * Representa un jugador registrado en el sistema.
 *
 * @author Jsyh
 * @version 1.0
 */
public class Jugador {

    private int id;

    private LocalDateTime fechaPartida;

    /**
     * Constructor del jugador.
     *
     * @param id identificador del jugador
     * @param fechaPartida fecha y hora de registro de la partida
     */
    public Jugador(int id, LocalDateTime fechaPartida) {
        this.id = id;
        this.fechaPartida = fechaPartida;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public LocalDateTime getFechaPartida() {
        return fechaPartida;
    }

    public void setFechaPartida(LocalDateTime fechaPartida) {
        this.fechaPartida = fechaPartida;
    }
}