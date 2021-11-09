## Fedora 34 - 35 | Instalación de MySQL 5.7

Documentación
- [A Quick Guide to Using the MySQL Yum Repository](https://dev.mysql.com/doc/mysql-yum-repo-quick-guide/en/)

Requisito
- Acceso Root
- Conexión a Internet


### Instalación de mysql-community.repo

- Descargar e instalar MySQL Repository

```sh
## Fedora 35
$ sudo dnf install http://repo.mysql.com/mysql80-community-release-fc35.rpm

## Fedora 34
$ sudo dnf install http://repo.mysql.com/mysql80-community-release-fc34.rpm
```

### Instalación de MySQL Workbench

```sh
$ sudo dnf install mysql-workbench-community
```