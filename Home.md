## Descripción
Esta herramienta realiza respaldos en la base de datos Oracle utilizando RMAN.

## Funciones
Recibe la política de respaldo (hora y minutos)
Recibe los objetos a respaldar (tablas, BD completa...)
Comprueba si la politica es válida
Corre el respaldo desde RMAN y almacena un log del proceso.

## Requisitos
BD en modo ARCHIVE
Tener un usuario llamado RMAN con contraseña RMAN
Configurar TNSNAMES con IP local
Haber registrado la base de datos en RMAN y creado el catalogo.

En SQL PLUS
CREATE USER RMAN IDENTIFIED BY RMAN DEFAULT USERS QUOTA UNLIMITED ON USERS;
GRANT CONNECT TO RMAN;
GRANT RECOVERY_CATALOG_OWNER TO RMAN;
GRANT RESOURCE TO RMAN;

En RMAN
CONNECT TARGET RMAN/RMAN@XE;
CONNECT CATALOG RMAN/RMAN@XE;
CREATE CATALOG;
REGISTER DATABASE;

## Desarrolladores
Kevin Morales Marín
