## PHP
1. Descargar `PHP 7.2 VC14 x86 Non Thread Safe`
	Zip [https://windows.php.net/download#php-7.2](https://windows.php.net/download#php-7.2)

2. Extraer y copiar contenido a `C:\php`

3. Añadir a PATH
    * Buscar `Editar las variables del entorno del sistema`
    * Botón `Variables del entorno` de abajo
    * Seleccionar entrada `Path`
    * Editar...
    * Nuevo
    * `C:\php`
    * Comprobar ejecutando `php -v` en una consola
	
4. php.ini

	* Ir a `C:\php`
	* Copiar `php.ini-development` como `php.ini`
	* Abrir `php.ini` con un editor de texto
	* Buscar `extension_dir = "ext"` y decomentar quitando `;` del principio
	* Decomentar las siguientes extensiones

```
        extension=php_bz2.dll
        extension=php_curl.dll
        extension=php_fileinfo.dll
        extension=php_gd2.dll
        extension=php_intl.dll
        extension=php_mbstring.dll
        extension=php_exif.dll
        extension=php_openssl.dll
        extension=php_pdo_mysql.dll
```
Guardar

## MariaDB
	
1. Descargar `MariaDB 10.3 Series` `mariadb-10.3.11-winx64.msi`
	https://downloads.mariadb.org/
	
	
	
2. Seguir el instalador (nota: por defecto viene marcado el instalar HeidiSQL)
	
	* En el paso de usuario/contraseña marcar `Use UTF8 as default server's character set`
