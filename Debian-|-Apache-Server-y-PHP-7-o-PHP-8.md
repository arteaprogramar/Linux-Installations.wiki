## Debian | Apache Server y PHP 7 o PHP 8+

El objetivo de las instrucciones es mostrar como se realiza la instalación del servidor Apache & la versión actual disponible en los repositorios oficiales de Debian.

### Requisitos
Instalación de "REMI Repository"

- Agregar el siguiente repositorio a Debian:

```sh
$ sudo add-apt-repository ppa:ondrej/php
```

### Relizar una actualizacion a los repositorios para obtener la metadata

```sh
$ sudo apt update
```

### Instalación de PHP siguiendo la nomenclatura php7.x o php8.x

```sh
$ sudo apt install php8.2 libapache2-mod-php8.2
```

### Instalación de las extensiones de PHP

```sh
$ sudo apt-get install  php8.2-cli php8.2-common php8.2-mysql php8.2-zip php8.2-gd php8.2-mbstring php8.2-curl php8.2-xml php8.2-bcmath php8.2-json php8.2-intl php8.2-pgsql php8.2-curl
```

### Comprobar instalación de PHP

```sh
$ sudo php -v
$ sudo php8.2 -v
```

### Comenzar Apache Service 

```sh
$ sudo systemctl start apache2.service
```

