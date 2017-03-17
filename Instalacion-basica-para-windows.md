# Instalación

Software necesario para antes del taller (windows 10).
    Necesitan installar lo siguiente.
* Xampp https://www.apachefriends.org/download.html
* Composer https://getcomposer.org/Composer-Setup.exe
* [Atom](https://atom.io/) | [PhpStorm](https://www.jetbrains.com/phpstorm/download/)  | [SublimeText](https://www.sublimetext.com/)
* Tener acceso a la terminal de windows

Abrimos atom  como administrador (esto es para poder editar los archivos de sistema  que se van a modificar).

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

Abrimos el CMD y no movemos al directorio  C:\xampp\htdocs, ejecutamos el siguiete comando:
composer global require "laravel/installer"