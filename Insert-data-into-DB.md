```
USE hardwarepair;
INSERT INTO tipus_equip(nom) VALUES("Portàtil");
INSERT INTO tipus_equip(nom) VALUES("Sobretaula");
INSERT INTO cliente VALUES ('12345678A', "User", "User User", "6666666666", "Aquesta es la meva adreça", '08225');
INSERT INTO cliente VALUES ('00000000T', "Usuari", "Temporal Temporal", "000000000", "Aquesta es la meva adreça", '08225');
INSERT INTO usuari(dni, nom, cognoms, telefon, adreca, codi_postal, `username`, `password`, is_administrador) VALUES ('12345678A', "User", "User User", "6666666666", "Aquesta es la meva adreça", '08225', "jaumecadafalch", "$2a$10$bVd.CYgKZ5nAyzHgv66XC.8CRQKN3x33kpzc4Z9a7T72k0ArKIhWm", true);
INSERT INTO usuari(dni, nom, cognoms, telefon, adreca, codi_postal, `username`, `password`, is_administrador) VALUES ('00000000T', "Usuari", "Temporal Temporal", "000000000", "Aquesta es la meva adreça", '08225', "usuaritemporal", "$2a$10$dkYg4icW7qPPZMO4j24Sneya1hqpNFJhVyj9U95Qupp0DwL6UptMG", false);
INSERT INTO equip VALUES ("3R4T68027RVSERT", '45934842R', 1, "Acer", "Aspire VX", "Ordinador portatil marca acer amb la pantalla trancada i el teclat no funciona");
INSERT INTO categoria(nom) VALUES ("Processador");
INSERT INTO categoria(nom) VALUES ("Placa Base");
INSERT INTO categoria(nom) VALUES ("Tarjeta Gràfica");
INSERT INTO categoria(nom) VALUES ("Memòria RAM");
INSERT INTO categoria(nom) VALUES ("Disc Dur");
INSERT INTO categoria(nom) VALUES ("Disc Solid");
INSERT INTO estat(nom) VALUES ("Pendent");
INSERT INTO estat(nom) VALUES ("En Procès");
INSERT INTO estat(nom) VALUES ("Resolt");
INSERT INTO estat(nom) VALUES ("Tancat");
INSERT INTO tipus_operacio(nom) VALUES ("Reparació");
INSERT INTO tipus_operacio(nom) VALUES ("Manteniment");
INSERT INTO rol(nom, `id_usuari`) VALUES ("admin", '1');
INSERT INTO rol(nom, `id_usuari`) VALUES ("usuari", '2');

INSERT INTO incidencia (id_incidencia, cliente_id, equip_a_reparar_id, solicitud_pressupost, garantia, num_factura_garantia, data_creacio, data_resolucio, descripcio_averia, preu_total, estat_id, tipus_operacio_id, tipus_equip, creador, reparador) 
VALUES (
'999',
"00000000T",
"3R4T68027RVSERT",
true,
true,
'RTYRU', 
'20-1-20',
'2022-1-4',
"Holaaaaaaaa",
'999.99',
1, 
1, 
1,
'45934842R',
'45934842R');
```