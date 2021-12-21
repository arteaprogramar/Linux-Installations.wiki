## CentOS Stream 9 | Instalación de Postgresql 1x y PGAdmin4

#### Consultar Plataforma Oficial

[Linux downloads (Red Hat family)](https://www.postgresql.org/download/linux/redhat/)


### Post-instalación

Cambiar contraseña del usuario `Postgres`

```sh
$ sudo passwd postgres
```

Entrar al usuario Postgres

```sh
$ su - postgres
```

Ejecutar la herramienta de administracion por consola para cambiar contraseña

```sh
$ psql
$ ALTER USER postgres WITH password 'xxxx';
```

### Instalación de PGAdmin4

[Consultar documentación para instalar PGAdmin4](https://www.pgadmin.org/download/pgadmin-4-python/)

### Post-installation de PgAdmin

Para tener acceso remoto a PostgreSQL es necesario editar dos archivos de configuración: `postgresql.conf` y `pg_hba.conf`

Configuración del archivo "postgresql.conf" mediante "nano"

```sh
$ sudo nano /var/lib/pgsql/12/data/postgresql.conf
```

Se buscará la linea con la  siguiente instrucción  `#listen_addresses=’listen’`
Se modificara de la siguiente manera

```sh
listen_addresses = '*'
```

Configuración del archivo "pg_hba.conf" mediante "nano"

```sh
$ sudo vi /var/lib/pgsql/11/data/pg_hba.conf
```

Se modificara la linea que contiene la conexion de "IPv4"

```sh
# host         all         all         127.0.0.1/32         ident
# A 
host           all         all         127.0.0.1/32         md5
```

Además se agregará una nueva conexión debajo de la linea anterior con la IP del Servidor Postgresql

```sh
host         all         all         xxx.xxx.xxx.xxx/32   md5
```

### Configuración del Firewall para conexiones remotas

```sh

$ sudo firewall-cmd --permanent --zone=public --add-service=mysql
$ sudo firewall-cmd --permanent --zone=public --add-port=3306/tcp
$ sudo systemctl restart firewalld.service
$ sudo systemctl restart mysqld

```