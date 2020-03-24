## Instalación
`lsb_release -a
No LSB modules are available.
Distributor ID:	Debian
Description:	Debian GNU/Linux 9.11 (stretch)
Release:	9.11
Codename:	stretch`

1. git clone https://github.com/datauy/d7main.git
2. cd d7main/sites/
3. git clone https://github.com/datauy/ReportaCiudad.git
4. cp default/default.settings.php ReportaCiudad/
5. cd ReportaCiudad/
6. mv default.settings.php settings.php
7. Modificar archivo de configuración con datos de la base:
	* ```php $databases['default']['default'] = array (
      'database' => 'reportaciudad',
      'username' => 'reportaciudad',
      'password' => 'test4321',
      'host' => 'localhost',
      'port' => '',
      'driver' => 'mysql',
      'prefix' => '',
    );```
8. Crear base de datos
	* `create user 'reportaciudad' @'localhost' identified by '<password>';`
	* `create database reportaciudad;`
	* `grant all privileges on database reportaciudad.* to 'reportaciudad'@'localhost';`
	* Testear conexión:
		- `mysql -u reportaciudad -p reportaciudad`
9. Cargar dump de base:
	* `cd backups/`
	* `gunzip ReportaCiudad-2019-07-08\:-0311.mysql.gz`
	* `mysql -u reportaciudad -p reportaciudad < ReportaCiudad-2019-07-08\:-0311.mysql`