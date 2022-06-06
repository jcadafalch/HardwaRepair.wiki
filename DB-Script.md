```
DROP DATABASE IF EXISTS hardwarepair;
CREATE DATABASE IF NOT EXISTS hardwarepair;
USE hardwarepair;

CREATE TABLE tipus_equip(
	id_tipus_equip INTEGER NOT NULL AUTO_INCREMENT,
	nom VARCHAR(30) NOT NULL,
	PRIMARY KEY (id_tipus_equip)
);

CREATE TABLE cliente(
	dni CHAR(9) NOT NULL,
    nom VARCHAR (30),
    cognoms VARCHAR (50),
    telefon VARCHAR (12) NOT NULL, -- +34 xxxxxxxxx
    adreca VARCHAR (30),
    codi_postal CHAR(5), -- 08225
    PRIMARY KEY (dni),
    CONSTRAINT uk_cliente_dni UNIQUE (dni)
);

CREATE TABLE equip(
	num_serie VARCHAR(20) NOT NULL,
    client_id CHAR(9) NOT NULL,
    tipus_equip_id INTEGER NOT NULL,
    marca VARCHAR (20),
    model VARCHAR (20),
    descripcio VARCHAR (255),
    PRIMARY KEY (num_serie),
    CONSTRAINT uk_equipAReparar_numSerie UNIQUE (num_serie),
    CONSTRAINT fk_equipAReparar_cliente FOREIGN KEY (client_id) REFERENCES cliente(dni),
    CONSTRAINT fk_equipAReparar_tipusEquip FOREIGN KEY (tipus_equip_id) REFERENCES tipus_equip(id_tipus_equip)
);

CREATE TABLE estat (
	id_estat INTEGER NOT NULL AUTO_INCREMENT,
	nom VARCHAR(20) NOT NULL,
	PRIMARY KEY (id_estat)
);

CREATE TABLE tipus_operacio(
	id_tipus_operacio INTEGER NOT NULL AUTO_INCREMENT,
	nom VARCHAR(20) NOT NULL,
    PRIMARY KEY (id_tipus_operacio)
);

CREATE TABLE usuari(
	`id_usuari` INT NOT NULL AUTO_INCREMENT,
	dni CHAR(9) NOT NULL,
    nom VARCHAR (30),
    cognoms VARCHAR (50),
    telefon VARCHAR (12) NOT NULL, -- +34 xxxxxxxxx
    adreca VARCHAR (30),
    codi_postal CHAR(5), -- 08225
	`username` VARCHAR(45) NULL,
    `password` VARCHAR(128) NULL,
    is_administrador BOOLEAN DEFAULT(FALSE),
    PRIMARY KEY (`id_usuari`),
    CONSTRAINT uk_cliente_dni UNIQUE (dni, username)
);


CREATE TABLE categoria(
	id_categoria INTEGER NOT NULL AUTO_INCREMENT,
	nom VARCHAR(20) NOT NULL,
	PRIMARY KEY (id_categoria)
);

CREATE TABLE producte(
	id_producte INTEGER NOT NULL AUTO_INCREMENT,
    nom VARCHAR(50) NOT NULL,
    marca VARCHAR(30) NOT NULL,
    preu_compra DECIMAL (7, 2) NOT NULL,
    preu_venda DECIMAL (7,2) NOT NULL,
    categoria_id INTEGER,
    PRIMARY KEY (id_producte),
    CONSTRAINT uk_producte_id_producte UNIQUE (id_producte),
    CONSTRAINT fk_producte_categoria FOREIGN KEY (categoria_id) REFERENCES categoria(id_categoria)
);

CREATE TABLE incidencia(
	id_incidencia INTEGER NOT NULL,
    cliente_id CHAR(9) NOT NULL,
    equip_a_reparar_id VARCHAR(20) NOT NULL,
    solicitud_pressupost BOOLEAN DEFAULT(FALSE),
    garantia BOOLEAN DEFAULT(FALSE),
    num_factura_garantia VARCHAR(30),
    data_creacio DATETIME NOT NULL,
    data_resolucio DATETIME,
    descripcio_averia VARCHAR(355),
    preu_total DECIMAL (7, 2),
    estat_id INTEGER NOT NULL,
    tipus_operacio_id INTEGER NOT NULL,
    tipus_equip INTEGER NOT NULL,
    creador CHAR(9) NOT NULL,
    reparador CHAR(9),
    PRIMARY KEY (id_incidencia),
    CONSTRAINT fk_incidencia_cliente FOREIGN KEY (cliente_id) REFERENCES cliente(dni),
	CONSTRAINT fk_incidencia_equipAReparar FOREIGN KEY (equip_a_reparar_id) REFERENCES equip(num_serie),
    CONSTRAINT fk_incidencia_creador FOREIGN KEY(creador) REFERENCES usuari(dni),
    CONSTRAINT fk_incidencia_reparador FOREIGN KEY(reparador) REFERENCES usuari(dni)
);

CREATE TABLE liniaReparacio(
	incidenciaId INTEGER NOT NULL,
    producteId INTEGER NOT NULL,
    quantitat TINYINT,
    PRIMARY KEY(incidenciaId, producteId),
    CONSTRAINT fk_liniaReparacio_incidencia FOREIGN KEY(incidenciaId) REFERENCES incidencia(id_incidencia),
    CONSTRAINT fk_liniaReparacio_producte FOREIGN KEY(producteId) REFERENCES producte(id_producte)
);

CREATE TABLE `hardwarepair`.`rol` (
  `id_rol` int NOT NULL AUTO_INCREMENT,
  `nom` varchar(45) DEFAULT NULL,
  `id_usuari` int DEFAULT NULL,
  PRIMARY KEY (`id_rol`),
  KEY `fkRolUsuari_idx` (`id_usuari`),
  CONSTRAINT `fkRolUsuari` FOREIGN KEY (`id_usuari`) REFERENCES `hardwarepair`.`usuari` (`id_usuari`)
);
```