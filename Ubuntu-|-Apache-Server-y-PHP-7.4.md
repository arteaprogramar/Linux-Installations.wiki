## Ubuntu | Instalación de Apache Server y PHP 7.4

El objetivo de las instrucciones es mostrar como se realiza la instalación del servidor Apache & PHP 7.4 en Ubuntu.

### Requisitos

- Contar con acceso administrativo
- Instalar el paquete `software-properties-common` 

```sh
$ apt -y install software-properties-common
```

- Instalación de `ppa:ondrej/php`

```sh
$ add-apt-repository ppa:ondrej/php
```

- Actualizar

```sh
$ apt-get update
```

### Instalar PHP 7.4

```sh
$ apt -y install php7.4
```

### Instalación de las extensiones de PHP 7.4

```sh
$ apt -y install php7.4-intl php7.4-cli php7.4-fpm php7.4-mysql php7.4-zip php7.4-devel php7.4-gd php7.4-mcrypt php7.4-mbstring php7.4-curl php7.4-xml php7.4-pear php7.4-bcmath php7.4-json php7.4-common
```


### Comprobar instalación de PHP

```sh
$ php -v
```

### Apache Service 

```sh
$ systemctl status apache2.service
$ systemctl start apache2.service
```

### Configurar del Firewall

```sh
$ firewall-cmd --get-active-zones
$ firewall-cmd --permanent --zone=public --add-service=http
$ systemctl restart firewalld.service
$ systemctl reload firewalld
```
