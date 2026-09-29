<img width="505" height="240" alt="image" src="https://github.com/user-attachments/assets/b66c566d-0aa3-40fb-8c21-0a99d6fbce65" />



codigo
[Ten.sql](https://github.com/user-attachments/files/32291109/Ten.sql)


-- ============================================================
-- BASE DE DATOS ALLTEN
-- ============================================================

DROP DATABASE IF EXISTS allten;

CREATE DATABASE allten;

USE allten;


-- ============================================================
-- TABLA: jugador
-- ============================================================

CREATE TABLE jugador (
    id INT AUTO_INCREMENT PRIMARY KEY,
    fecha_partida DATE NOT NULL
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


-- ============================================================
-- DATOS DE PRUEBA
-- ============================================================

INSERT INTO jugador (fecha_partida)
VALUES
('2026-09-28'),
('2026-09-27');


-- ============================================================
-- PARTIDAS
-- ============================================================

INSERT INTO partida
(jugador_id, fecha, tiempo, puntaje)
VALUES
(1, '2026-09-28 20:00:00', '00:02:35', 8),
(1, '2026-09-28 20:10:00', '00:03:12', 10),
(2, '2026-09-27 18:30:00', '00:04:05', 7);


-- ============================================================
-- RESULTADOS DE LA PARTIDA 1
-- ============================================================

INSERT INTO resultado
(partida_id, resultado, dato)
VALUES
(1, 'Correcto', 10),
(1, 'Incorrecto', 5),
(1, 'Correcto', 8);


-- ============================================================
-- RESULTADOS DE LA PARTIDA 2
-- ============================================================

INSERT INTO resultado
(partida_id, resultado, dato)
VALUES
(2, 'Correcto', 10),
(2, 'Correcto', 10),
(2, 'Correcto', 10);


-- ============================================================
-- RESULTADOS DE LA PARTIDA 3
-- ============================================================

INSERT INTO resultado
(partida_id, resultado, dato)
VALUES
(3, 'Correcto', 9),
(3, 'Incorrecto', 4);


-- ============================================================
-- CONSULTA PARA VER LAS PARTIDAS Y SUS RESULTADOS
-- ============================================================

SELECT
    j.id AS jugador_id,
    p.id AS partida_id,
    p.fecha,
    p.tiempo,
    p.puntaje,
    r.id AS resultado_id,
    r.resultado,
    r.dato
FROM jugador j
INNER JOIN partida p
    ON j.id = p.jugador_id
INNER JOIN resultado r
    ON p.id = r.partida_id
ORDER BY p.id, r.id;