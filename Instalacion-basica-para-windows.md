# Instalación

Software necesario para antes del taller (windows 10).
    Necesitan installar lo siguiente.
* Xampp https://www.apachefriends.org/download.html
* Composer https://getcomposer.org/Composer-Setup.exe
* [Atom](https://atom.io/) | [PhpStorm](https://www.jetbrains.com/phpstorm/download/)  | [SublimeText](https://www.sublimetext.com/)
* [Paquete de visual  studio 2013](http://www.microsoft.com/en-us/download/confirmation.aspx?id=40784)
Tener permisos de adistrador (esto es para poder editar los archivos de sistema  que se van a modificar).
* [Mysql desde linea de comandos](https://dev.mysql.com/downloads/utilities/)

Abrimos la aplicación XAMP como administrador
    En la sección de php, le damos click en config
    Ledamos click en php.ini
    Y  vamos a cambiar  las  siguientes lineas:
`

    ;extension=php_openssl.dll
    ;extension=php_curl.dll
    ;extension=php_sockets.dll
`
    a:
`

    extension=php_openssl.dll
    extension=php_curl.dll
    extension=php_sockets.dll
`

Editamos el archivo  con permisos de administrador  C:\Windows\System32\drivers\etc\hosts y agregamos lo siguiente:

`127.0.0.1         tallerphp.dev`
