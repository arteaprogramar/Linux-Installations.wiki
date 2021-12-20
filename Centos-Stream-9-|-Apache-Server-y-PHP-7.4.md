## CentOS Stream 9 | Instalación de Apache Server y PHP 7.4

El objetivo de las instrucciones es mostrar como se realiza la instalación del servidor Apache & PHP 7.4.

### Requisitos
Instalación de "REMI Repository"

- Add Remi repository to CentOS Stream 9:

```sh
$ sudo dnf -y install https://rpms.remirepo.net/enterprise/remi-release-9.rpm
```

### Instalación de DNF Pluggin si no esta instalado

```sh
$ sudo dnf -y install dnf-plugins-core
```

### Habilitar REMI Repo 

```sh
$ sudo dnf config-manager --set-enabled remi
```

### Instalar PHP 7.4

```sh
$ sudo dnf --enablerepo=remi install php74 httpd php74-php-common
```

### Instalación de las extensiones de PHP 7.4 

```sh
$ sudo dnf --enablerepo=remi install php74-php-intl php74-php-cli php74-php-fpm php74-php-mysqlnd php74-php-zip php74-php-devel php74-php-gd php74-php-mcrypt php74-php-mbstring php74-php-curl php74-php-xml php74-php-pear php74-php-bcmath php74-php-json
```

### Instalación de PHP Composer

```sh
$ sudo dnf install php php-composer-installers
```

### Comprobar instalación de PHP

```sh
$ sudo php74 -v
```

### Comenzar Apache Service 

```sh
$ sudo systemctl start httpd.service
```

### Configurar del Firewall

```sh
$ sudo firewall-cmd --get-active-zones
$ sudo firewall-cmd --permanent --zone=public --add-service=http
$ sudo systemctl restart firewalld.service
$ sudo systemctl reload firewalld
```
