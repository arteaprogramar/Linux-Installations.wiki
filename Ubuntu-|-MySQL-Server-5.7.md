## Ubuntu 21+ | Instalación de MySQL 5.7

Documentación
- [A Quick Guide to Using the MySQL APT Repository](https://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/#repo-qg-apt-select-series)

Requisito
- Acceso Root
- Conexión a Internet
- Consultar la última versión del MySQL APT Repository (https://dev.mysql.com/downloads/repo/apt/)


### Instalación del MySQL APT Repository 

- Descargar MySQL Repository

```sh
$ cd /home/username/Download
$ wget http://repo.mysql.com/mysql-apt-config_0.8.20-1_all.deb
```

- Instalación del MySQL Repository

```sh
$ su
$ dpkg -i http://repo.mysql.com/mysql-apt-config_0.8.20-1_all.deb
```

### Instalación de MySQL

Continuar con el asistente de instalación de MySQL.

- Forzar instalación de MySQL 5.7

```sh
$ apt update
$ apt install -f mysql-client=5.7* mysql-community-server=5.7* mysql-server=5.7*

```

### Configuración del servicio de MySQLServer

```sh
$ sudo systemctl start mysqld

$ sudo systemctl status mysqld

```

### Configuración básica de seguridad de MySQL

```sh

$ mysql_secure_installation

```

### Configuración del Firewall para conexiones remotas

```sh

$ sudo firewall-cmd --permanent --zone=public --add-service=mysql
$ sudo firewall-cmd --permanent --zone=public --add-port=3306/tcp
$ sudo systemctl restart firewalld.service
$ sudo systemctl restart mysqld

```
