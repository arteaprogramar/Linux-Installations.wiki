## Instalación de MySQL 5.7 en Manjaro o ArchLinux

El objetivo de esta publicación es ayudarte a instalar MySQL 5.7 siguiendo la documentación oficial de MySQL Dev.

### Requisitos

- Acceso administrativo
- Conocimientos básicos en el uso de la terminal
- Tener instalado YAY (AUR Helper)

### Material 

- Documentación: **Installing MySQL on Unix/Linux Using Generic Binaries** [https://dev.mysql.com/doc/refman/5.7/en/binary-installation.html](https://dev.mysql.com/doc/refman/5.7/en/binary-installation.html)
- Descargar: **MySQL binary distribution** [https://downloads.mysql.com/archives/community/](https://downloads.mysql.com/archives/community/)

### Paquetes necesarios en Manjaro y/o ArchLinux

Antes o durante la instalación de MySQL es necesario instalar los siguientes paquetes en tu distribución

```sh
$ sudo pacman -S libaio
$ sudo pacman -S numactl
$ yay -S ncurses5-compat-libs
```

### Importante

Recuerda guardar **TU CONTRASEÑA TEMPORAL**

### Continua las instrucciones del video
[Manjaro - ArchLinux | Como instalar MySQL Server 5.7 en Manjaro 21 o en cualquier GNULinux](https://www.youtube.com/watch?v=EBeDCWXg9Qs&)

### Continua instrucciones de la documentación
[2.2 Installing MySQL on Unix/Linux Using Generic Binaries](https://dev.mysql.com/doc/refman/5.7/en/binary-installation.html)