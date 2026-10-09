<img width="653" height="229" alt="image" src="https://github.com/user-attachments/assets/ef0d076e-d462-4c12-b91e-0b4d3830d1a5" />

-- ============================================================
-- BASE DE DATOS ALLTEN
-- ============================================================

CREATE DATABASE IF NOT EXISTS allten;
USE allten;

-- ============================================================
-- ELIMINAR TABLAS EN ORDEN INVERSO A SUS RELACIONES
-- ============================================================

DROP TABLE IF EXISTS resultado;
DROP TABLE IF EXISTS partida;
DROP TABLE IF EXISTS jugador;

-- ============================================================
-- TABLA: jugador
-- ============================================================

CREATE TABLE jugador (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    fecha DATE NOT NULL
);

-- ============================================================
-- TABLA: partida
-- Un jugador puede tener muchas partidas
-- ============================================================

CREATE TABLE partida (
    id INT AUTO_INCREMENT PRIMARY KEY,
    jugador_id INT NOT NULL,
    fecha DATETIME NOT NULL,
    tiempo TIME NOT NULL,
    puntaje INT NOT NULL,

    CONSTRAINT fk_partida_jugador
        FOREIGN KEY (jugador_id)
        REFERENCES jugador(id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);

-- ============================================================
-- TABLA: resultado
-- Una partida puede tener muchos resultados
-- ============================================================

CREATE TABLE resultado (
    id INT AUTO_INCREMENT PRIMARY KEY,
    partida_id INT NOT NULL,
    resultado VARCHAR(255) NOT NULL,
    dato INT NOT NULL,

    CONSTRAINT fk_resultado_partida
        FOREIGN KEY (partida_id)
        REFERENCES partida(id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
