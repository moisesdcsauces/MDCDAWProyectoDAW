# Guía de Instalación y Configuración: Ubuntu Server (MDC-USED)
*(Servidor de desarrollo para aplicaciones web basadas en el uso de PHP)*

---

## Índice de Contenidos

- [Guía de Instalación y Configuración: Ubuntu Server (MDC-USED)](#guía-de-instalación-y-configuración-ubuntu-server-mdc-used)
  - [Índice de Contenidos](#índice-de-contenidos)
  - [1. Configuración Inicial](#1-configuración-inicial)
    - [1.1. Preparación e Instalación del SO](#11-preparación-e-instalación-del-so)
    - [1.2. Configuración de Red y Cambio de Nombre](#12-configuración-de-red-y-cambio-de-nombre)
    - [1.3. Actualización, Fecha y Antivirus](#13-actualización-fecha-y-antivirus)
    - [1.4. Comprobación del Sistema](#14-comprobación-del-sistema)
    - [1.5. Cuentas del Servidor Web](#15-cuentas-del-servidor-web)
  - [2. Cuentas de Administración](#2-cuentas-de-administración)
    - [2.1. Cuentas Administradoras (`miadmin`, `miadmin2`)](#21-cuentas-administradoras-miadmin-miadmin2)
  - [3. SSH (OpenSSH)](#3-ssh-openssh)
    - [3.1. Comprobación del Servicio](#31-comprobación-del-servicio)
    - [3.2. Conexión desde el Cliente](#32-conexión-desde-el-cliente)
  - [4. UFW (Cortafuegos)](#4-ufw-cortafuegos)
    - [4.1. Activación y Regla de SSH](#41-activación-y-regla-de-ssh)
    - [4.2. Puertos de Escucha de los Servicios](#42-puertos-de-escucha-de-los-servicios)
    - [4.3. Comprobaciones](#43-comprobaciones)
  - [5. Apache2 (Servidor Web)](#5-apache2-servidor-web)
    - [5.1. Instalación y Configuración Básica](#51-instalación-y-configuración-básica)
    - [5.2. Redirección ErrorLog y ErrorDocument (404)](#52-redirección-errorlog-y-errordocument-404)
    - [5.3. Habilitar .htaccess (AllowOverride)](#53-habilitar-htaccess-allowoverride)
    - [5.4. Configuración HTTPS (Certificado SSL MDC)](#54-configuración-https-certificado-ssl-mdc)
    - [5.5. Redirección de HTTP a HTTPS](#55-redirección-de-http-a-https)
    - [5.6. Sitios Virtuales y DirectoryIndex](#56-sitios-virtuales-y-directoryindex)
      - [5.6.1. Registro DNS (tipo A)](#561-registro-dns-tipo-a)
      - [5.6.2. Usuario enjaulado y permisos (`operadorMoises`)](#562-usuario-enjaulado-y-permisos-operadormoises)
      - [5.6.3. Sitio virtual basado en nombre](#563-sitio-virtual-basado-en-nombre)
      - [5.6.4. Activar el sitio](#564-activar-el-sitio)
      - [5.6.5. Transferir la aplicación y comprobar](#565-transferir-la-aplicación-y-comprobar)
      - [5.6.6. HTTPS y .htaccess del proyecto](#566-https-y-htaccess-del-proyecto)
    - [5.7. SFTP (Usuarios Enjaulados)](#57-sftp-usuarios-enjaulados)
      - [5.7.1. Copia de seguridad de sshd\_config](#571-copia-de-seguridad-de-sshd_config)
      - [5.7.2. Grupo sftpusers](#572-grupo-sftpusers)
      - [5.7.3. Creación del usuario enjaulado](#573-creación-del-usuario-enjaulado)
      - [5.7.4. Permisos de la jaula y carpeta httpdocs](#574-permisos-de-la-jaula-y-carpeta-httpdocs)
      - [5.7.5. Configuración de sshd\_config](#575-configuración-de-sshd_config)
      - [5.7.6. Reinicio y comprobación](#576-reinicio-y-comprobación)
    - [5.8. Módulos de Apache2](#58-módulos-de-apache2)
      - [5.8.1. Instalación y activación](#581-instalación-y-activación)
      - [5.8.2. Tabla de módulos de Apache2](#582-tabla-de-módulos-de-apache2)
  - [6. Cuenta de Desarrollo (Operador Web)](#6-cuenta-de-desarrollo-operador-web)
    - [6.1. Creación del Usuario y Permisos Web](#61-creación-del-usuario-y-permisos-web)
  - [7. Ejecución PHP con PHP-FPM](#7-ejecución-php-con-php-fpm)
    - [7.1. Instalación de PHP-FPM](#71-instalación-de-php-fpm)
    - [7.2. Integración de PHP-FPM con Apache2](#72-integración-de-php-fpm-con-apache2)
    - [7.3. Configuración de php.ini para Desarrollo](#73-configuración-de-phpini-para-desarrollo)
    - [7.4. Módulo Xdebug](#74-módulo-xdebug)
      - [7.4.1. Instalación de Xdebug](#741-instalación-de-xdebug)
      - [7.4.2. Configuración del módulo (xdebug.ini)](#742-configuración-del-módulo-xdebugini)
      - [7.4.3. Activación en PHP-FPM y reinicio de servicios](#743-activación-en-php-fpm-y-reinicio-de-servicios)
      - [7.4.4. Comprobación](#744-comprobación)
      - [7.4.5. Cortafuegos y log de Xdebug](#745-cortafuegos-y-log-de-xdebug)
    - [7.5. Extensiones de PHP-FPM](#75-extensiones-de-php-fpm)
      - [7.5.1. Instalación](#751-instalación)
      - [7.5.2. Tabla de extensiones de PHP-FPM](#752-tabla-de-extensiones-de-php-fpm)
  - [8. MariaDB (Servidor de Base de Datos)](#8-mariadb-servidor-de-base-de-datos)
    - [8.1. Instalación y Acceso Remoto](#81-instalación-y-acceso-remoto)
    - [8.2. Creación de Usuario Administrador](#82-creación-de-usuario-administrador)
    - [8.3. Asistente de Seguridad](#83-asistente-de-seguridad)
  - [9. phpMyAdmin](#9-phpmyadmin)
  - [10. Herramientas de Desarrollo (phpDocumentor)](#10-herramientas-de-desarrollo-phpdocumentor)
  - [11. Node.js con Proxy Inverso de Apache2](#11-nodejs-con-proxy-inverso-de-apache2)
    - [11.1. Instalación de Node.js](#111-instalación-de-nodejs)
    - [11.2. Despliegue de la Aplicación](#112-despliegue-de-la-aplicación)
    - [11.3. Modo de la Aplicación (NODE\_ENV) y Modo Watch](#113-modo-de-la-aplicación-node_env-y-modo-watch)
    - [11.4. Registros DNS (tipo A)](#114-registros-dns-tipo-a)
    - [11.5. Sitio Virtual con Proxy Inverso](#115-sitio-virtual-con-proxy-inverso)
    - [11.6. Servicio systemd](#116-servicio-systemd)
    - [11.7. Comprobaciones](#117-comprobaciones)

---

## 1. Configuración Inicial

### 1.1. Preparación e Instalación del SO

*   **Nombre de la máquina:** `MDC-USED`
*   **RAM:** `2048 MB` (2 GB)
*   **Particiones:** `150GB` (`/`), `350GB` (`/var`) y `4GB` de `swap`.

Para verificar tu sistema operativo, versión y particiones:

    uname -a
    lsb_release -a
    lsblk
    df -h
    lsblk -fm
    lsblk -a
    fdisk -l

### 1.2. Configuración de Red y Cambio de Nombre

Asegúrate de que el nombre del host sea correcto:

    sudo hostnamectl set-hostname MDC-USED
    sudo nano /etc/hosts

Para configurar la red estática editamos Netplan:

    cd /etc/netplan
    ls
    sudo cp 00-installer-config.yaml 00-installer-config.yaml.backup
    sudo nano 00-installer-config.yaml

**Opción A: Parámetros de Red en CLASE (IES Los Sauces)**:

    network:
      ethernets:
        enp0s3:
          addresses:
           - 10.199.9.184/22
          nameservers:
             addresses:
             - 10.151.123.21
             - 10.151.126.21
             search: [educa.jcyl.es]
          routes:
              - to: default
                via: 10.199.8.1
      version: 2

**Opción B: Parámetros de Red en CASA**:

    network:
      ethernets:
        enp0s3:
          addresses:
           - 192.168.1.100/24
          nameservers:
             addresses:
             - 8.8.8.8
             - 8.8.4.4
          routes:
              - to: default
                via: 192.168.1.1
      version: 2

Aplica los cambios de la red elegida:

    sudo netplan apply

Para comprobar la red y DNS:

    ip a
    ip r
    resolvectl status

### 1.3. Actualización, Fecha y Antivirus

Actualización del sistema y configuración de zona horaria:

    sudo apt update && sudo apt upgrade -y
    date
    sudo timedatectl set-timezone Europe/Madrid

Instalar y actualizar Antivirus ClamAV:

    sudo apt install clamav clamav-daemon -y
    sudo systemctl stop clamav-freshclam
    sudo freshclam
    sudo systemctl start clamav-freshclam
    sudo systemctl enable clamav-freshclam

### 1.4. Comprobación del Sistema

Desde el terminal (CMD) de tu máquina anfitriona, comprueba que el servidor responde:

    ping 10.199.9.184

*La conexión remota por SSH se explica en el apartado [3. SSH (OpenSSH)](#3-ssh-openssh).*

### 1.5. Cuentas del Servidor Web

Resumen de todas las cuentas que existen en `MDC-USED` y para qué se usa cada una:

| Cuenta | Tipo | Grupo principal / secundarios | Home / Directorio | Acceso | Uso | Apartado |
|---|---|---|---|---|---|---|
| `miadmin` | Sistema | `miadmin` / `sudo`, `adm`... | `/home/miadmin` | SSH | Administrador principal (creado al instalar Ubuntu). | 2.1 |
| `miadmin2` | Sistema | `miadmin2` / `sudo`, `adm`, `cdrom`, `dip`, `plugdev`, `lxd` | `/home/miadmin2` | SSH | Administrador de respaldo. | 2.1 |
| `operadorweb` | Sistema | `www-data` | `/var/www/html` | SSH / SFTP | Desarrollo y publicación del sitio principal. | 6.1 |
| `enjaulado1` | Sistema | `www-data` / `sftpusers` | `/var/www/enjaulado1` (jaula) | Solo SFTP | Publica su web en `httpdocs`, sin salir de su jaula. | 5.7 |
| `operadorMoises` | Sistema | `operadorMoises` | `/var/www/moisesmdcdwesproyectotema4` (jaula en `/var/www`) | Solo SFTP | Publica la aplicación del sitio virtual `moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es`. | 5.6 |
| `www-data` | Sistema (servicio) | `www-data` | `/var/www` | Sin login | Usuario con el que se ejecutan Apache2 y PHP-FPM. | 5 y 7 |
| `root` (MariaDB) | Base de datos | — | — | `sudo mariadb` (*unix_socket*) | Administración local de MariaDB. | 8.2 |
| `adminsql` | Base de datos | — | — | Remoto (`'%'`) y phpMyAdmin | Administrador de MariaDB con todos los privilegios. | 8.2 |
| `phpmyadmin` | Base de datos | — | — | Local | Creado por `dbconfig-common` para la base de datos interna de phpMyAdmin. | 9 |

Comprobar las cuentas de sistema y sus grupos:

    cat /etc/passwd | grep -E "miadmin|operadorweb|enjaulado"
    groups operadorweb enjaulado1

Comprobar las cuentas de MariaDB:

    sudo mariadb -e "SELECT User, Host FROM mysql.user;"

---

## 2. Cuentas de Administración

### 2.1. Cuentas Administradoras (`miadmin`, `miadmin2`)

Crear `miadmin2` y añadirlo a varios grupos administrativos:

    sudo useradd -m -G sudo,adm,cdrom,dip,plugdev,lxd -s /bin/bash miadmin2
    sudo passwd miadmin2

Comprobar pertenencia a grupos:

    cat /etc/group | grep miadmin
    cat /etc/passwd | grep miadmin

---

## 3. SSH (OpenSSH)

### 3.1. Comprobación del Servicio

Comprobamos que el servidor SSH está activo:

    sudo systemctl status ssh

*La regla del cortafuegos para el puerto `22` se añade en el apartado [4.1](#41-activación-y-regla-de-ssh).*

### 3.2. Conexión desde el Cliente

Desde el terminal (CMD) o MobaXterm de tu máquina anfitriona:

    ssh miadmin@10.199.9.184

---

## 4. UFW (Cortafuegos)

### 4.1. Activación y Regla de SSH

Permitimos primero el puerto de SSH y después habilitamos el cortafuegos (en este orden, para no perder la conexión si estamos trabajando por SSH):

    sudo ufw allow 22
    sudo ufw enable

El resto de reglas se añaden al instalar cada servicio (Apache2 en el apartado 5, MariaDB en el apartado 8). En la tabla del apartado 4.2 aparece el resumen completo.

### 4.2. Puertos de Escucha de los Servicios

Resumen de todos los puertos que utilizan los servicios instalados en `MDC-USED`:

| Servicio | Puerto | Protocolo | Sentido | Regla UFW | Observaciones |
|---|---|---|---|---|---|
| SSH (OpenSSH) | `22` | TCP | Entrada | `sudo ufw allow 22` | Administración remota (`miadmin`) desde CMD o MobaXterm. |
| SFTP | `22` | TCP | Entrada | (la misma de SSH) | Va sobre SSH. Lo usan NetBeans, VS Code y MobaXterm con `operadorweb` y los usuarios enjaulados (apartado 5.7). |
| Apache2 HTTP | `80` | TCP | Entrada | `sudo ufw allow 80` | Redirige a HTTPS mediante el `.htaccess` (apartado 5.5). |
| Apache2 HTTPS | `443` | TCP | Entrada | `sudo ufw allow 443` | Sitio seguro `default-ssl.conf` con certificado autofirmado. |
| phpMyAdmin | `80` / `443` | TCP | Entrada | (las de Apache) | No tiene puerto propio, se sirve desde Apache en `/phpmyadmin`. |
| MariaDB | `3306` | TCP | Entrada | `sudo ufw allow 3306` | Escucha en todas las interfaces (`bind-address = 0.0.0.0`). |
| PHP-FPM 8.5 | — | Socket Unix | Local | No necesaria | No usa puerto TCP: Apache le pasa las peticiones por `/run/php/php8.5-fpm.sock`. |
| Xdebug 3 | `9003` | TCP | **Salida** (servidor → cliente) | No necesaria | El que escucha es **NetBeans en el cliente**. Se abre en el Firewall de Windows. |
| ClamAV (clamd) | — | Socket Unix | Local | No necesaria | Socket `/var/run/clamav/clamd.ctl`. |
| ClamAV (freshclam) | `443` | TCP | Salida | No necesaria | Descarga de firmas de virus desde Internet. |
| DNS (systemd-resolved) | `53` | UDP/TCP | Local / Salida | No necesaria | Escucha solo en `127.0.0.53`; consulta a los DNS del Netplan. |

### 4.3. Comprobaciones

Ver las reglas activas del cortafuegos:

    sudo ufw status numbered

Ver todos los puertos TCP/UDP en escucha y qué proceso los usa:

    sudo ss -tulpn

Ver el socket de PHP-FPM:

    sudo ss -xlp | grep php

Desde el cliente Windows (PowerShell) se puede comprobar si un puerto del servidor está accesible:

    Test-NetConnection 10.199.9.184 -Port 3306

---

## 5. Apache2 (Servidor Web)

### 5.1. Instalación y Configuración Básica

Instalación de Apache y apertura del puerto 80:

    sudo apt update
    sudo apt install apache2 -y
    sudo ufw allow 80
    sudo systemctl status apache2

### 5.2. Redirección ErrorLog y ErrorDocument (404)

Creamos un directorio para los errores en la raíz web:

    sudo mkdir /var/www/html/error
    sudo touch /var/www/html/error/error.log

Editamos el VirtualHost por defecto (`000-default.conf`):

    cd /etc/apache2/sites-available
    sudo cp 000-default.conf 000-default.conf.backup
    sudo nano 000-default.conf

Dentro de `<VirtualHost *:80>`, añade o modifica:

    ErrorLog /var/www/html/error/error.log
    ErrorDocument 404 /error/404.html

### 5.3. Habilitar .htaccess (AllowOverride)

Usar el comando `sudo a2enmod rewrite` para activar el modulo de rewrite

Entrar al archivo de configuracion usando `sudo nano /etc/apache2/apache2.conf`

**Modificar el valor de AllowOverride en el archivo:**
```bash
<Directory /var/www/>
  ...
  AllowOverride All
</Directory>

ServerName mdc-used
```

Comprobacion del archivo: `sudo apache2ctl configtest`

Recarga del servicio: `sudo systemctl reload apache2`

Reinicio del servicio: `sudo systemctl restart apache2`

### 5.4. Configuración HTTPS (Certificado SSL MDC)

Generar un certificado SSL almacena información básica sobre un sitio y lo acompaña de un archivo de claves para manejar datos cifrados de forma segura. Generaremos la clave privada y el CSR (Certificate Signing Request) que garantiza la integridad y autenticación.

Activamos el módulo SSL de Apache, que se basa en OpenSSL para proporcionar el modo de criptografía:

    sudo a2enmod ssl

Comando para crear los archivos del certificado:

    sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt

Información solicitada por el sistema (CSR):
*   **Country Name:** `ES`
*   **State or Province Name:** `ZAMORA`
*   **Locality Name:** `BENAVENTE`
*   **Organization Name:** `IES LOS SAUCES` (Preferente en mayúsculas).
*   **Organizational Unit Name:** `INFORMATICA`
*   **Common Name:** `mdc-used` (Nombre del dominio/servidor sin espacios).
*   **Email Address:** (Dejar en blanco).

Configuración del sitio virtual seguro:

    cd /etc/apache2/sites-available/
    sudo cp default-ssl.conf default-ssl.conf.backup
    sudo nano default-ssl.conf

Configuración dentro de `<VirtualHost *:443>`:

    ServerAdmin webmaster@localhost
    ServerName 10.199.9.184
    DocumentRoot /var/www/html
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
    SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
    ErrorLog ${APACHE_LOG_DIR}/mdc-ssl-error.log
    CustomLog ${APACHE_LOG_DIR}/mdc-ssl-access.log combined

Activación del sitio virtual seguro:

    sudo a2ensite default-ssl.conf
    sudo ufw allow 443
    sudo systemctl restart apache2

Comprobación desde el navegador estableciendo una conexión segura: `https://10.199.9.184`.

### 5.5. Redirección de HTTP a HTTPS

Para activar este servicio se tiene que hacer con el operadorweb desde el CMD o MobaXterm.

Activamos el módulo rewrite, necesario para redirigir de un sitio a otro:

    sudo a2enmod rewrite

En el archivo `.htaccess` (previamente activado), añadimos las directivas de redirección:

    sudo nano /var/www/html/.htaccess

Añade lo siguiente:

    RewriteEngine On
    RewriteCond %{SERVER_PORT} 80
    RewriteRule ^(.*)$ https://10.199.9.184/$1 [R,L]

*Explicación de directivas:* `RewriteEngine On` habilita el módulo. `RewriteCond %{SERVER_PORT} 80` indica que todas las peticiones al puerto 80 pasen por la regla especificada. `[R,L]` realiza la redirección y deshabilita que reglas de reescritura posteriores afecten a la URL.

Reinicia y testea:

    sudo apache2ctl configtest
    sudo systemctl reload apache2

### 5.6. Sitios Virtuales y DirectoryIndex

Un **sitio virtual basado en nombre** permite servir varias webs desde la misma IP: Apache mira el nombre que ha escrito el navegador (la cabecera `Host`) y elige el sitio cuyo `ServerName` coincide. En este apartado publicamos la aplicación del Tema 4 en el subdominio `moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es`, con su propia carpeta y un usuario enjaulado (`operadorMoises`) que solo puede acceder a ella.

Orden de los pasos:

1.  Registro DNS (que el nombre apunte a la IP del servidor).
2.  Usuario enjaulado y permisos.
3.  Sitio virtual.
4.  Activar el sitio.
5.  Transferir la aplicación y comprobar.
6.  HTTPS y .htaccess del proyecto.

| Dato | Valor |
|---|---|
| Nombre del sitio | `moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es` |
| IP (máquina virtual) | `10.199.9.184` |
| Jaula SFTP | `/var/www` |
| Raíz web (`DocumentRoot`) | `/var/www/moisesmdcdwesproyectotema4` |
| Usuario enjaulado | `operadorMoises` |
| Fichero del sitio | `/etc/apache2/sites-available/mdcdwesproyectotema4.conf` |

#### 5.6.1. Registro DNS (tipo A)

Para que el nombre `moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es` lleve a la máquina virtual, se añade un registro en el DNS de nuestro dominio desde **Plesk**:

1.  En **Sitios web y dominios**, sobre el dominio `moisesadomcru.ieslossauces.es`, se entra en **Hosting y DNS** → **DNS**.
2.  Se pulsa **Añadir registro** y se rellena:
    *   **Tipo de registro:** `A` (asocia un nombre a una dirección IPv4).
    *   **Nombre de dominio:** `moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es`
    *   **Dirección IP:** la de la máquina virtual, `10.199.9.184`.
3.  Se pulsa **Aceptar** y después **Actualizar** para aplicar los cambios en el DNS.

*La IP `10.199.9.184` es privada, así que el nombre solo lleva a la máquina virtual desde dentro de la red del instituto.*

Si se trabaja fuera de esa red (por ejemplo en casa), se puede hacer lo mismo en el cliente Windows editando como administrador el fichero `C:\Windows\System32\drivers\etc\hosts` y añadiendo la línea con la IP de la máquina en casa (apartado 1.2, opción B):

    192.168.1.100    moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es

Comprobamos desde el cliente (CMD) que el nombre se resuelve a la IP del servidor:

    nslookup moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es
    ping moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es

#### 5.6.2. Usuario enjaulado y permisos (`operadorMoises`)

El sitio se guarda en `/var/www/moisesmdcdwesproyectotema4` y el usuario `operadorMoises` escribe **directamente en esa carpeta** por SFTP, sin poder escribir en ninguna otra.

SSH exige que la raíz de la jaula sea de `root` y que el usuario no pueda escribir en ella. Como el usuario tiene que escribir en la carpeta del proyecto, la jaula no puede ser esa carpeta: se usa como jaula `/var/www` (que ya es de `root`) y al conectarse el usuario empieza directamente en su carpeta.

    /var/www/                              → raíz de la jaula (root, solo lectura para el usuario)
    └── moisesmdcdwesproyectotema4/        → operadorMoises:www-data, el único sitio donde escribe

Comprobamos que `/var/www` es de `root` y nadie más puede escribir en ella:

    ls -ld /var/www

Resultado esperado:

    drwxr-xr-x 5 root root 4096 Nov 30 08:43 /var/www

Creamos el usuario con la carpeta del proyecto como home. Se crea con su propio grupo (`operadorMoises`), **sin** meterlo en `www-data`: así no puede escribir en otras carpetas de `/var/www` que tienen permisos de escritura para ese grupo (como `/var/www/html`):

    sudo useradd -m -d /var/www/moisesmdcdwesproyectotema4 -s /usr/sbin/nologin operadorMoises
    sudo passwd operadorMoises

La carpeta del proyecto es del usuario y del grupo `www-data`, para que Apache pueda leer lo que suba:

    sudo chown operadorMoises:www-data -R /var/www/moisesmdcdwesproyectotema4
    sudo chmod 2775 -R /var/www/moisesmdcdwesproyectotema4
    ls -ld /var/www/moisesmdcdwesproyectotema4

Resultado esperado:

    drwxrwsr-x 2 operadorMoises www-data 4096 Nov 30 08:43 /var/www/moisesmdcdwesproyectotema4

*El `2` de `2775` es el bit **setgid**: todo lo que suba el usuario hereda el grupo `www-data`.*

Por último se añade su bloque en `sshd_config`. Va **antes** del bloque `Match Group sftpusers` del apartado [5.7](#57-sftp-usuarios-enjaulados), porque SSH aplica la primera regla que coincide:

    sudo nano /etc/ssh/sshd_config

    Match User operadorMoises
    ChrootDirectory /var/www
    ForceCommand internal-sftp -u 2 -d /moisesmdcdwesproyectotema4
    AllowTcpForwarding no
    PermitTunnel no
    X11Forwarding no

*   `ChrootDirectory /var/www`: encierra al usuario en `/var/www`, que es de `root`.
*   `ForceCommand internal-sftp -u 2 -d /moisesmdcdwesproyectotema4`: solo puede usar SFTP, los ficheros que suba quedan con permisos `664` (umask `002`) y al conectarse empieza directamente en la carpeta del proyecto (`-d`).
*   `AllowTcpForwarding no`, `PermitTunnel no`, `X11Forwarding no`: impiden usar la conexión para túneles o reenvío gráfico.

Comprobamos la sintaxis y reiniciamos SSH:

    sudo sshd -t
    sudo systemctl restart ssh

#### 5.6.3. Sitio virtual basado en nombre

Los sitios se configuran en `/etc/apache2`:

*   `sites-available/`: ficheros de configuración de todos los sitios.
*   `sites-enabled/`: enlaces a los sitios activos (los crea `a2ensite`).

Creamos el fichero del sitio como copia del sitio por defecto (`000-default.conf`) y lo editamos:

    cd /etc/apache2/sites-available
    sudo cp 000-default.conf mdcdwesproyectotema4.conf
    sudo nano mdcdwesproyectotema4.conf

Lo dejamos con el siguiente contenido:

    <VirtualHost *:80>
        ServerName moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/moisesmdcdwesproyectotema4

        ErrorLog ${APACHE_LOG_DIR}/mdcdwesproyectotema4-error.log
        CustomLog ${APACHE_LOG_DIR}/mdcdwesproyectotema4-access.log combined
    </VirtualHost>

**Explicación de las directivas:**
*   `ServerName`: el nombre por el que responde este sitio. Es lo que lo hace un sitio **basado en nombre**.
*   `DocumentRoot`: la carpeta del proyecto, la única en la que puede escribir el usuario enjaulado.
*   No hace falta un bloque `<Directory>` en el sitio: la carpeta está dentro de `/var/www`, que ya tiene `AllowOverride All` en `apache2.conf` (apartado [5.3](#53-habilitar-htaccess-allowoverride)). Por eso funciona el `.htaccess` del proyecto, donde van el índice, el listado de carpetas y la redirección a HTTPS (apartado [5.6.6](#566-https-y-htaccess-del-proyecto)).
*   `ErrorLog` / `CustomLog`: logs propios del sitio, separados de los del sitio por defecto.

#### 5.6.4. Activar el sitio

Activamos el sitio (crea el enlace en `sites-enabled`), comprobamos la sintaxis y recargamos Apache:

    sudo a2ensite mdcdwesproyectotema4.conf
    sudo apache2ctl configtest
    sudo systemctl reload apache2

Comprobamos que Apache reconoce el sitio:

    sudo apache2ctl -S
    ls -l /etc/apache2/sites-enabled

#### 5.6.5. Transferir la aplicación y comprobar

Con `operadorMoises` se sube la aplicación por SFTP (MobaXterm o `sftp` desde CMD) a la carpeta del proyecto (dentro de la sesión SFTP se ve como `/moisesmdcdwesproyectotema4` y es donde empieza al conectarse):

    sftp operadorMoises@10.199.9.184

*   **Aplicación:** se descomprime el ZIP de la release en el cliente y se sube el contenido a la carpeta del proyecto (el usuario enjaulado no tiene shell para descomprimir en el servidor).
*   **Base de datos:** se crea con los scripts del proyecto desde phpMyAdmin (apartado [9](#9-phpmyadmin)) o con `adminsql`.
*   **Configuración:** se revisa el fichero de conexión a la base de datos (`config/`) para que apunte a este servidor.

Comprobamos desde el navegador del cliente:

    http://moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es

Debe abrirse el índice del Tema 4. Si aparece la página por defecto de Apache, el nombre no coincide con el `ServerName` o el sitio no está activo (`sudo apache2ctl -S`).

#### 5.6.6. HTTPS y .htaccess del proyecto

Para que el sitio funcione por HTTPS se añade al mismo fichero `mdcdwesproyectotema4.conf` un `VirtualHost` en el puerto `443` con el certificado del apartado [5.4](#54-configuración-https-certificado-ssl-mdc):

    <VirtualHost *:443>
        ServerName moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/moisesmdcdwesproyectotema4

        SSLEngine on
        SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
        SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key

        ErrorLog ${APACHE_LOG_DIR}/mdcdwesproyectotema4-ssl-error.log
        CustomLog ${APACHE_LOG_DIR}/mdcdwesproyectotema4-ssl-access.log combined
    </VirtualHost>

Comprobamos y recargamos:

    sudo apache2ctl configtest
    sudo systemctl reload apache2

La redirección de HTTP a HTTPS, el índice y el listado de carpetas van en el `.htaccess` de la raíz del proyecto (`/var/www/moisesmdcdwesproyectotema4/.htaccess`), que sube el propio `operadorMoises` con la aplicación:

    # Indice del proyecto
    DirectoryIndex indexProyectoTema4.php

    # Si se entra en una carpeta sin indice no se muestra el listado de archivos: da un error 403
    Options -Indexes

    # Redireccion de HTTP a HTTPS
    RewriteEngine On
    RewriteCond %{SERVER_PORT} 80
    RewriteRule ^(.*)$ https://moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es/$1 [R,L]

*   `DirectoryIndex`: el fichero que se abre al entrar en el sitio sin indicar ninguno.
*   `Options -Indexes`: si se entra en una carpeta sin índice no se muestra el listado de archivos (error 403).
*   `RewriteEngine` / `RewriteCond` / `RewriteRule`: igual que en el apartado [5.5](#55-redirección-de-http-a-https), todas las peticiones que llegan por el puerto `80` se redirigen a la misma ruta por HTTPS.

Desde el navegador, `http://moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es` debe redirigir a `https://moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es`.

*El certificado es autofirmado y su `Common Name` es `mdc-used`, así que el navegador mostrará un aviso de seguridad que hay que aceptar. Para que el nombre coincida se puede generar otro certificado con el mismo comando del apartado 5.4 poniendo `moisesmdcdwesproyectotema4.moisesadomcru.local.ieslossauces.es` en el `Common Name`.*

### 5.7. SFTP (Usuarios Enjaulados)

Un usuario **enjaulado** (*chroot*) solo puede conectarse por SFTP y queda encerrado en su propio directorio (`/var/www/enjaulado1`): no puede subir a la raíz del sistema, ni abrir una shell, ni hacer túneles. Dentro de su jaula tendrá la carpeta `httpdocs`, que es donde sube su web.

Todo el proceso se hace con `miadmin`.

#### 5.7.1. Copia de seguridad de `sshd_config`

Entramos en la carpeta de configuración de SSH y hacemos copia del fichero del servidor:

    cd /etc/ssh
    ls
    sudo cp sshd_config sshd_config.bk2026

#### 5.7.2. Grupo `sftpusers`

Creamos el grupo al que pertenecerán todos los usuarios enjaulados y comprobamos que existe:

    sudo groupadd sftpusers
    cat /etc/group | grep sftp

Resultado esperado: `sftpusers:x:1002:`

#### 5.7.3. Creación del usuario enjaulado

Creamos `enjaulado1` con grupo principal `www-data`, grupo secundario `sftpusers` y su home en `/var/www/enjaulado1`:

    sudo useradd -g www-data -G sftpusers -m -d /var/www/enjaulado1 enjaulado1
    sudo passwd enjaulado1

*   `-g www-data`: grupo principal, para que Apache pueda leer sus ficheros.
*   `-G sftpusers`: grupo secundario, es el que activa la jaula en `sshd_config`.
*   `-m -d /var/www/enjaulado1`: crea el directorio home en esa ruta.

#### 5.7.4. Permisos de la jaula y carpeta `httpdocs`

SSH exige que el directorio de la jaula pertenezca a `root` y que **nadie más pueda escribir en él**; si no, rechaza la conexión:

    sudo chown root:root /var/www/enjaulado1
    sudo chmod 755 /var/www/enjaulado1
    ls -l /var/www/enjaulado1

Como el usuario no puede escribir en la raíz de su jaula, le creamos la carpeta `httpdocs`, que sí será suya:

    sudo mkdir /var/www/enjaulado1/httpdocs
    sudo chmod 2775 -R /var/www/enjaulado1/httpdocs
    sudo chown enjaulado1:www-data -R /var/www/enjaulado1/httpdocs
    ls -l /var/www/enjaulado1

Resultado esperado:

    drwxrwsr-x 2 enjaulado1 www-data 4096 Nov 11 08:43 httpdocs

*El `2` de `2775` es el bit **setgid** (la `s` en `rwsr`): todo lo que se cree dentro de `httpdocs` hereda el grupo `www-data`.*

#### 5.7.5. Configuración de `sshd_config`

Editamos el fichero:

    sudo nano /etc/ssh/sshd_config

Comentamos la línea del subsistema SFTP original y añadimos la de `internal-sftp`:

    # Subsystem     sftp    /usr/lib/openssh/sftp-server

    Subsystem sftp internal-sftp

Y **al final del fichero** añadimos el bloque para el grupo `sftpusers`:

    Match Group sftpusers
    ChrootDirectory %h
    ForceCommand internal-sftp -u 2
    AllowTcpForwarding no
    PermitTunnel no
    X11Forwarding no

**Explicación de las directivas:**
*   `Subsystem sftp internal-sftp`: usa el servidor SFTP interno de OpenSSH, que funciona dentro de la jaula sin necesitar binarios ni librerías dentro de ella.
*   `Match Group sftpusers`: las líneas siguientes solo se aplican a los usuarios de ese grupo. Debe ir al final, porque todo lo que va detrás de un `Match` pertenece a ese bloque.
*   `ChrootDirectory %h`: encierra al usuario en su home (`%h` = `/var/www/enjaulado1`).
*   `ForceCommand internal-sftp -u 2`: solo puede usar SFTP (no shell). `-u 2` es la umask `002`, así los ficheros que suba quedan con permisos `664` y las carpetas con `775` (escritura para el grupo `www-data`).
*   `AllowTcpForwarding no`, `PermitTunnel no`, `X11Forwarding no`: impiden usar la conexión para túneles o reenvío gráfico.

#### 5.7.6. Reinicio y comprobación

Comprobamos la sintaxis del fichero (si no muestra nada, está bien) y reiniciamos SSH:

    sudo sshd -t
    sudo systemctl restart ssh

Desde el cliente (CMD) nos conectamos con el usuario enjaulado:

    sftp enjaulado1@10.199.9.184

Dentro de la sesión, `pwd` debe mostrar `/` (la raíz de su jaula) y `ls` solo la carpeta `httpdocs`. Si intentamos `ssh enjaulado1@10.199.9.184`, la conexión se cierra porque no tiene permitida la shell.

### 5.8. Módulos de Apache2

Para que el servidor de desarrollo funcione igual que el de explotación, se activan en Apache2 los mismos módulos que tiene activados Plesk (**Herramientas y configuración** → **Módulos Apache**). Plesk usa el modo MPM **Event**, que es también el que usa Ubuntu con PHP-FPM.

#### 5.8.1. Instalación y activación

Algunos módulos no vienen con Apache2 y se instalan con su paquete:

    sudo apt install libapache2-mod-fcgid libapache2-mod-passenger apache2-suexec-pristine -y

Activamos todos los módulos de la tabla del apartado 5.8.2 (los que ya estén activos, `a2enmod` lo indica y no hace nada):

    sudo a2enmod access_compat auth_basic authn_core authz_core autoindex cgid deflate dir fcgid filter headers include negotiation passenger proxy proxy_fcgi proxy_http proxy_wstunnel reqtimeout rewrite setenvif socache_shmcb suexec userdir

Comprobamos que el modo MPM es `event`, la sintaxis, y reiniciamos Apache:

    a2query -M
    sudo apache2ctl configtest
    sudo systemctl restart apache2

Listamos los módulos cargados para compararlos con los de Plesk:

    sudo apache2ctl -M | sort

*Con el MPM `event`, `mod_cgi` no se puede usar (solo funciona con `prefork`): en su lugar se activa `cgid`, que hace lo mismo y es el que se carga en Ubuntu.*

#### 5.8.2. Tabla de módulos de Apache2

| Módulo | Función | Cómo se activa |
|---|---|---|
| `access_compat` | Permite las directivas antiguas de control de acceso (`Order`, `Allow`, `Deny`) de Apache 2.2. | Viene activado |
| `auth_basic` | Autenticación HTTP básica (usuario y contraseña en la ventana del navegador). | Viene activado |
| `authn_core` | Núcleo de la autenticación: permite crear proveedores de autenticación. | `a2enmod` |
| `authz_core` | Núcleo de la autorización: directivas `Require`. | Viene activado |
| `autoindex` | Genera el listado de archivos de una carpeta sin índice (se desactiva por proyecto con `Options -Indexes`). | Viene activado |
| `cgi` / `cgid` | Ejecuta scripts CGI. Con MPM `event` se usa `cgid`. | `a2enmod` |
| `deflate` | Comprime con gzip las respuestas (HTML, CSS, JS) para que la web cargue más rápido. | Viene activado |
| `dir` | Índice de las carpetas con `DirectoryIndex`. | Viene activado |
| `fcgid` | Ejecuta aplicaciones FastCGI (Plesk lo usa para PHP en modo FastCGI). | Paquete `libapache2-mod-fcgid` |
| `filter` | Permite aplicar filtros al contenido de las respuestas (lo usa `deflate`). | Viene activado |
| `headers` | Permite añadir, cambiar o quitar cabeceras HTTP (`Header set ...`). | `a2enmod` |
| `include` | Server Side Includes (SSI): incluir ficheros dentro de páginas HTML. | `a2enmod` |
| `negotiation` | Elige la versión de un recurso según el idioma o el tipo que acepta el navegador. | Viene activado |
| `passenger` | Servidor de aplicaciones para Ruby, Node.js y Python. | Paquete `libapache2-mod-passenger` |
| `proxy` | Base del proxy de Apache: reenviar peticiones a otro servidor. | `a2enmod` |
| `proxy_fcgi` | Proxy FastCGI: es el que pasa las peticiones PHP a PHP-FPM (apartado 7.2). | `a2enmod` |
| `proxy_http` | Proxy para HTTP y HTTPS. | `a2enmod` |
| `proxy_wstunnel` | Proxy para WebSockets. | `a2enmod` |
| `reqtimeout` | Pone límites de tiempo a las peticiones (protege de conexiones lentas). | Viene activado |
| `rewrite` | Reescritura y redirección de URLs (redirección a HTTPS del apartado 5.5). | `a2enmod` |
| `setenvif` | Crea variables de entorno según la petición (por ejemplo, pasar la cabecera `Authorization` a PHP-FPM). | Viene activado |
| `socache_shmcb` | Caché de sesiones SSL en memoria compartida, para que HTTPS vaya más rápido. | `a2enmod` |
| `suexec` | Ejecuta los scripts CGI con el usuario del sitio y no con `www-data`. | Paquete `apache2-suexec-pristine` |
| `userdir` | Permite webs personales de cada usuario en `http://servidor/~usuario`. | `a2enmod` |

*No se desactivan los módulos que Ubuntu trae activos y no aparecen en la lista de Plesk (como `mime`, `alias` o `env`): Plesk los tiene integrados y son necesarios para que Apache funcione.*

---

## 6. Cuenta de Desarrollo (Operador Web)

### 6.1. Creación del Usuario y Permisos Web

Creamos el usuario `operadorweb` forzando que su home sea la raíz web y asignándolo al grupo `www-data`:

    sudo useradd -M -d /var/www/html -N -g www-data -s /bin/bash operadorweb
    sudo passwd operadorweb

Le asignamos la propiedad del directorio y permisos:

    sudo chown -R operadorweb:www-data /var/www/html
    sudo chmod -R 775 /var/www/html

---

## 7. Ejecución PHP con PHP-FPM

### 7.1. Instalación de PHP-FPM

Instalación del servicio:

    sudo apt install php8.5-fpm -y

### 7.2. Integración de PHP-FPM con Apache2

Configurar Apache2 con php8.5-fpm:

    sudo a2enmod proxy_fcgi setenvif

Activar la configuración de php8.5-fpm:

    sudo a2enconf php8.5-fpm

Reiniciar ambos servicios para aplicar los cambios:

    sudo systemctl restart php8.5-fpm
    sudo systemctl restart apache2

### 7.3. Configuración de php.ini para Desarrollo

Hacer copia de seguridad y editar:

    cd /etc/php/8.5/fpm/
    sudo cp php.ini php.ini.bk2026
    sudo nano php.ini

Modifica las siguientes directivas para tu entorno de desarrollo:

    memory_limit = 256M
    upload_max_filesize = 100M
    max_execution_time = 360
    date.timezone = Europe/Madrid
    display_errors = On
    error_reporting = E_ALL
    display_startup_errors = On
    log_errors = On
    error_log = /var/log/php_errors.log

Aplica los cambios:

    sudo systemctl restart php8.5-fpm.service

### 7.4. Módulo Xdebug

Xdebug 3 es una extensión de PHP que permite depurar el código paso a paso (breakpoints, inspección de variables, pila de llamadas) desde el IDE del cliente de desarrollo (NetBeans).

La conexión de depuración funciona **al revés** de lo habitual: el navegador hace la petición HTTP al servidor y es el **servidor (Xdebug)** quien abre la conexión DBGP hacia el **cliente (NetBeans)**, que está escuchando en el puerto `9003`.

    ┌──────────────────────────────┐     1. Petición HTTP/HTTPS     ┌──────────────────────────────┐
    │   W11ED (Cliente Windows)    │ ─────────────────────────────> │       MDC-USED (Ubuntu)      │
    │  Firefox + NetBeans (9003)   │                                │  Apache2 + PHP-FPM 8.5       │
    │                              │ <───────────────────────────── │  Xdebug 3                    │
    └──────────────────────────────┘   2. Conexión Xdebug (DBGP)    └──────────────────────────────┘
                                          al puerto 9003 del cliente

*La configuración de la parte del cliente (NetBeans, firewall de Windows y mapeo de rutas) está en la documentación del Cliente de Desarrollo, apartado **5.5 Depuración**.*

#### 7.4.1. Instalación de Xdebug

Instalamos el paquete de Xdebug para nuestra versión de PHP:

    sudo apt update
    sudo apt install php8.5-xdebug -y

*Si el paquete `php8.5-xdebug` no estuviera disponible en los repositorios, se puede compilar con PECL:*

    sudo apt install php8.5-dev php-pear -y
    sudo pecl install xdebug

#### 7.4.2. Configuración del módulo (xdebug.ini)

En Ubuntu con PHP-FPM, la configuración del módulo está en la carpeta `mods-available`. Hacemos copia de seguridad y editamos:

    cd /etc/php/8.5/mods-available/
    sudo cp xdebug.ini xdebug.ini.bk2026
    sudo nano xdebug.ini

Dejamos el contenido del fichero así:

    [xdebug]
    zend_extension=xdebug.so
    xdebug.mode=debug
    xdebug.start_with_request=yes
    xdebug.discover_client_host=true
    xdebug.client_port=9003
    xdebug.idekey=NetBeans
    xdebug.log=/var/log/xdebug.log

**Explicación de las directivas:**
*   `zend_extension=xdebug.so`: Carga la extensión Xdebug en PHP.
*   `xdebug.mode=debug`: Activa el modo de depuración paso a paso (breakpoints, trazado).
*   `xdebug.start_with_request=yes`: Inicia la depuración en todas las peticiones, sin tener que añadir nada a la URL.
*   `xdebug.discover_client_host=true`: Xdebug detecta automáticamente la IP del cliente que ha hecho la petición HTTP y le devuelve la conexión de depuración. Así funciona igual en clase y en casa sin cambiar la IP.
*   `xdebug.client_port=9003`: Puerto del cliente donde escucha NetBeans (es el puerto por defecto de Xdebug 3; Xdebug 2 usaba el `9000`).
*   `xdebug.idekey=NetBeans`: Identificador de la sesión. **Debe coincidir** con el *Session ID* configurado en NetBeans.
*   `xdebug.log=/var/log/xdebug.log`: Fichero de log, muy útil cuando la conexión no funciona.

*Nota: no usamos `/tmp/xdebug.log` porque el servicio `php8.5-fpm` tiene su propia carpeta `/tmp` privada (`PrivateTmp`) y el log no aparecería en el `/tmp` normal.*

Creamos el fichero de log y se lo damos al usuario con el que se ejecuta PHP-FPM (`www-data`):

    sudo touch /var/log/xdebug.log
    sudo chown www-data:www-data /var/log/xdebug.log

#### 7.4.3. Activación en PHP-FPM y reinicio de servicios

Habilitamos el módulo para la SAPI de FPM y reiniciamos los servicios:

    sudo phpenmod -v 8.5 -s fpm xdebug
    sudo systemctl restart php8.5-fpm
    sudo systemctl restart apache2

#### 7.4.4. Comprobación

Comprobamos que PHP-FPM ha cargado la extensión:

    php-fpm8.5 -m | grep -i xdebug

Para verlo también desde el navegador, creamos (con el `operadorweb`) un fichero de prueba:

    nano /var/www/html/xdebuginfo.php

Con el siguiente contenido:

    <?php
    xdebug_info();

Accedemos a `https://10.199.9.184/xdebuginfo.php` y comprobamos que aparece **Step Debugger: ✔ enabled** y los valores configurados (`client_port 9003`, `idekey NetBeans`...). **Borramos el fichero después** para no dejar información del servidor a la vista:

    rm /var/www/html/xdebuginfo.php

#### 7.4.5. Cortafuegos y log de Xdebug

**Cortafuegos:** En el servidor **no hace falta abrir ningún puerto en UFW**, ya que la conexión de Xdebug es de **salida** (del servidor hacia el puerto `9003` del cliente) y UFW permite las conexiones salientes por defecto (ver tabla del apartado 4.2). La regla que sí es necesaria es la de **entrada** en el Firewall de Windows del cliente (ver Cliente de Desarrollo, apartado 5.5).

**Log:** Si NetBeans se queda en *"Waiting For Connection"*, revisamos en tiempo real el log mientras recargamos la página en el navegador:

    sudo tail -f /var/log/xdebug.log

*   `Connecting to configured address/port: ...` seguido de `Could not connect`: el Firewall de Windows está bloqueando el puerto `9003` o NetBeans no está escuchando.
*   No aparece nada: la extensión no se ha cargado (revisar el apartado 7.4.4).

### 7.5. Extensiones de PHP-FPM

Igual que con Apache, se instalan en PHP-FPM las mismas extensiones que tiene activadas Plesk (**Herramientas y configuración** → **Configuración de PHP** → **8.5.13 Aplicación FPM** → **Extensiones**).

#### 7.5.1. Instalación

Muchas extensiones vienen ya con el paquete `php8.5-common` (`fileinfo`, `pdo`, `phar`, `posix`, `sodium`, `sysvmsg`, `sysvsem`, `sysvshm`). El resto se instala con su paquete:

    sudo apt update
    sudo apt install php8.5-bcmath php8.5-curl php8.5-dba php8.5-enchant php8.5-gd php8.5-imagick php8.5-imap php8.5-intl php8.5-ldap php8.5-mbstring php8.5-mysql php8.5-odbc php8.5-pgsql php8.5-pspell php8.5-redis php8.5-soap php8.5-sqlite3 php8.5-tidy php8.5-xml php8.5-zip -y

*Desde PHP 8.4, `imap` y `pspell` ya no forman parte de PHP y pasaron a PECL. Si `apt` dice que no encuentra `php8.5-imap` o `php8.5-pspell`, se instalan con `sudo pecl install imap` y `sudo pecl install pspell`.*

Reiniciamos PHP-FPM y comprobamos las extensiones cargadas:

    sudo systemctl restart php8.5-fpm
    php-fpm8.5 -m

En Plesk están **desactivadas** `snmp` y `xdebug`. `snmp` no se instala. `xdebug` se mantiene en el servidor de desarrollo porque es necesaria para depurar (apartado 7.4), pero no debe activarse nunca en explotación.

#### 7.5.2. Tabla de extensiones de PHP-FPM

| Extensión | Función | Paquete |
|---|---|---|
| `bcmath` | Operaciones matemáticas con números de precisión arbitraria (por ejemplo, cantidades de dinero). | `php8.5-bcmath` |
| `curl` | Hacer peticiones HTTP a otros servidores desde PHP (APIs). | `php8.5-curl` |
| `dba` | Acceso a bases de datos de tipo clave-valor (Berkeley DB). | `php8.5-dba` |
| `dom` | Leer y crear documentos XML con DOM (`DOMDocument`, ejercicios 07 y 08 del Tema 4). | `php8.5-xml` |
| `enchant` | Corrector ortográfico. | `php8.5-enchant` |
| `fileinfo` | Detectar el tipo de un fichero por su contenido (útil al subir archivos). | `php8.5-common` |
| `gd` | Crear y modificar imágenes (redimensionar, recortar, miniaturas). | `php8.5-gd` |
| `imagick` | Tratamiento de imágenes avanzado con ImageMagick. | `php8.5-imagick` |
| `imap` | Leer correo electrónico por IMAP y POP3. | `php8.5-imap` (o PECL) |
| `intl` | Internacionalización: fechas, números y monedas según el idioma (`IntlDateFormatter`). | `php8.5-intl` |
| `ldap` | Conexión con directorios LDAP (por ejemplo, Active Directory). | `php8.5-ldap` |
| `mbstring` | Funciones para cadenas con caracteres multibyte (tildes, ñ) en UTF-8. | `php8.5-mbstring` |
| `mysqli` | Conexión con MariaDB/MySQL con MySQLi (ejercicio 01 del Tema 4). | `php8.5-mysql` |
| `mysqlnd` | Driver nativo de MySQL que usan `mysqli` y `pdo_mysql`. | `php8.5-mysql` |
| `odbc` | Conexión con bases de datos por ODBC. | `php8.5-odbc` |
| `pdo` | Capa de acceso a bases de datos PDO. | `php8.5-common` |
| `pdo_mysql` | Driver PDO para MariaDB/MySQL (todos los proyectos con base de datos). | `php8.5-mysql` |
| `pdo_odbc` | Driver PDO para ODBC. | `php8.5-odbc` |
| `pdo_pgsql` | Driver PDO para PostgreSQL. | `php8.5-pgsql` |
| `pdo_sqlite` | Driver PDO para SQLite. | `php8.5-sqlite3` |
| `pgsql` | Conexión con PostgreSQL. | `php8.5-pgsql` |
| `phar` | Ejecutar y crear ficheros `.phar` (como Composer o phpDocumentor). | `php8.5-common` |
| `posix` | Funciones del sistema POSIX (usuarios, procesos). | `php8.5-common` |
| `pspell` | Corrector ortográfico con Aspell. | `php8.5-pspell` (o PECL) |
| `redis` | Conexión con Redis (caché y sesiones en memoria). | `php8.5-redis` |
| `soap` | Servicios web SOAP. | `php8.5-soap` |
| `sodium` | Cifrado moderno (libsodium). | `php8.5-common` |
| `sqlite3` | Conexión con bases de datos SQLite. | `php8.5-sqlite3` |
| `sysvmsg` | Colas de mensajes entre procesos (System V). | `php8.5-common` |
| `sysvsem` | Semáforos entre procesos (System V). | `php8.5-common` |
| `sysvshm` | Memoria compartida entre procesos (System V). | `php8.5-common` |
| `tidy` | Limpiar y corregir HTML. | `php8.5-tidy` |
| `xmlreader` | Leer XML de forma secuencial, sin cargarlo entero en memoria. | `php8.5-xml` |
| `xmlwriter` | Escribir XML de forma secuencial. | `php8.5-xml` |
| `xsl` | Transformaciones XSLT de documentos XML. | `php8.5-xml` |
| `zip` | Crear y leer ficheros ZIP. | `php8.5-zip` |

---

## 8. MariaDB (Servidor de Base de Datos)

### 8.1. Instalación y Acceso Remoto

Instalación:

    sudo apt install mariadb-server -y

Para permitir conexiones remotas:

    sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf

Cambia `bind-address = 127.0.0.1` a `bind-address = 0.0.0.0` y reinicia:

    sudo systemctl restart mariadb
    sudo ufw allow 3306

### 8.2. Creación de Usuario Administrador

Crearemos tu usuario `adminsql` ya que root funciona por *unix_socket*:

    sudo mariadb

Dentro de SQL ejecuta:

    CREATE USER 'adminsql'@'%' IDENTIFIED BY 'paso';
    GRANT ALL PRIVILEGES ON *.* TO 'adminsql'@'%' WITH GRANT OPTION;
    FLUSH PRIVILEGES;
    EXIT;

### 8.3. Asistente de Seguridad

Asegura el servidor ejecutando este script y siguiendo las instrucciones en pantalla:

    sudo mariadb-secure-installation

---

## 9. phpMyAdmin

Antes de instalar, vemos qué módulos tenemos para compararlos después:

    php -m > /home/miadmin/listadomodulos.txt

Instalamos, seleccionamos *Apache* y confirmamos la base de datos `dbconfig-common`:

    sudo apt install phpmyadmin -y
    php -m > /home/miadmin/listadomodulos2.txt
    diff /home/miadmin/listadomodulos.txt /home/miadmin/listadomodulos2.txt

Configuramos el acceso en Apache creando un enlace simbólico:

    sudo ln -sf /etc/phpmyadmin/apache.conf /etc/apache2/conf-available/phpmyadmin.conf
    sudo a2enconf phpmyadmin
    sudo systemctl restart apache2

---

## 10. Herramientas de Desarrollo (phpDocumentor)

---

## 11. Node.js con Proxy Inverso de Apache2

La aplicación de Node.js escucha solo en `127.0.0.1:3000`, así que desde fuera no se puede llegar a ella. Apache2 recibe las peticiones por HTTPS y se las reenvía (**proxy inverso**). El cliente solo habla con Apache2 y nunca ve la dirección interna de Node.js.

    Navegador ──HTTPS──> Apache2 (443) ──HTTP──> Node.js (127.0.0.1:3000)

### 11.1. Instalación de Node.js

Se instala la versión 26 desde el repositorio de NodeSource:

    sudo apt update
    sudo apt install -y curl ca-certificates
    curl -fsSL https://deb.nodesource.com/setup_26.x -o nodesource_setup.sh
    sudo -E bash nodesource_setup.sh
    sudo apt install -y nodejs
    node -v
    npm -v

![Repositorio de NodeSource](../images/node-repositorio-nodesource.png)

![Instalación de nodejs](../images/node-instalacion.png)

![Versiones de Node.js y npm](../images/node-versiones.png)

### 11.2. Despliegue de la Aplicación

Carpeta para las aplicaciones de Node.js, propiedad de `operadorweb`:

    sudo mkdir -p /var/www/node
    sudo chown operadorweb:www-data /var/www/node
    sudo chmod 2775 /var/www/node

![Creación de /var/www/node](../images/node-carpeta-var-www-node.png)

Se sube la aplicación (por SFTP con `operadorweb`) a `/var/www/node/inventarioMinecraft` y se comprueba que responde **dentro** del servidor:

    cd /var/www/node/inventarioMinecraft
    node server.js
    curl -i http://127.0.0.1:3000/inventario

![Aplicación subida por SFTP](../images/node-carpeta-sftp.png)

![Arranque manual de la aplicación](../images/node-arranque-manual.png)

![Prueba con curl dentro del servidor](../images/node-curl-inventario.png)

Debe devolver `HTTP/1.1 200 OK` con el JSON del inventario. Desde el cliente Windows, en cambio, el puerto 3000 **no** debe responder:

    curl.exe -m 5 http://192.168.1.100:3000/

`curl` hace peticiones HTTP desde la terminal y muestra la respuesta del servidor. Opciones útiles: `-i` (cabeceras y contenido), `-I` (solo cabeceras, petición `HEAD`), `-v` (petición y respuesta completas), `-m 5` (tiempo máximo), `-k` (aceptar un certificado autofirmado).

### 11.3. Modo de la Aplicación (NODE_ENV) y Modo Watch

La variable de entorno `NODE_ENV` indica el modo de la aplicación:

| Modo | Uso |
|---|---|
| `development` | Mientras se programa: más mensajes en consola y reinicio automático. |
| `production` | La aplicación real: sin mensajes de depuración. |
| `test` | Pruebas automáticas. |
| `staging` | Copia de producción para probar antes de publicar. |

En `server.js`, después de los `import`, se leen el modo y el puerto con un valor por defecto:

    const MODO = process.env.NODE_ENV ?? "development";
    const PUERTO = process.env.PORT ?? 3000;

![Constantes MODO y PUERTO en server.js](../images/node-constantes-modo-puerto.png)

Las peticiones solo se muestran en consola en desarrollo:

    if (MODO === "development") {
      console.log(req.method + " " + req.url);
    }

Y el servidor escucha solo en el propio equipo:

    servidor.listen(PUERTO, "127.0.0.1", () => {
      console.log("Servidor en modo " + MODO + " funcionando en http://127.0.0.1:" + PUERTO + "/");
    });

![listen con MODO y PUERTO](../images/node-listen.png)

Scripts en `package.json`:

    "scripts": {
      "start": "node server.js",
      "dev": "node --watch server.js"
    },

![Scripts de package.json](../images/node-package-json-scripts.png)

Modos de arranque (desde la carpeta de la aplicación, con `operadorweb`):

    NODE_ENV=development npm run dev
    NODE_ENV=production npm start

![Arranque en modo development con watch](../images/node-npm-run-dev.png)

- `node --watch` vigila `server.js` y los ficheros que importa, y reinicia la aplicación al guardarlos (`Restarting 'server.js'`). Si la aplicación falla, se queda esperando cambios (`Waiting for file changes before restarting...`). No vigila `inventario.json`, así que guardar el inventario no la reinicia.
- `NODE_ENV=production` delante del comando crea la variable solo para esa ejecución. En PowerShell sería `$env:NODE_ENV = "production"; npm start`.
- `node --check server.js` comprueba la sintaxis sin arrancar la aplicación.

### 11.4. Registros DNS (tipo A)

Los nombres `.local.ieslossauces.es` solo los resuelve el DNS del instituto. Para que el sitio funcione en casa y en clase, se crean dos registros en la zona pública `moisesadomcru.ieslossauces.es` de Plesk (**Configuración de DNS** > **Añadir registro**, no como subdominio, que se quedaría con la IP de Plesk):

| Tipo | Nombre | IP | Uso |
|---|---|---|---|
| `A` | `casa-inventariominecraft` | `192.168.1.100` | MDC-USED en casa |
| `A` | `clase-inventariominecraft` | `10.199.9.184` | MDC-USED en el aula |

Se usan dos nombres distintos porque dos registros A con el mismo nombre se reparten al azar (*round robin*). Comprobación desde Windows:

    nslookup casa-inventariominecraft.moisesadomcru.ieslossauces.es
    nslookup clase-inventariominecraft.moisesadomcru.ieslossauces.es

![Registro A de casa en Plesk](../images/node-dns-casa.png)

![Registro A de clase en Plesk](../images/node-dns-clase.png)

![Comprobación con nslookup](../images/node-nslookup.png)

Estos registros publican en Internet IPs privadas de la red de casa y del aula. Desde fuera no son accesibles, pero revelan cómo está organizada cada red (A tener en cuenta).

### 11.5. Sitio Virtual con Proxy Inverso

Módulos necesarios:

    sudo a2enmod proxy proxy_http headers rewrite ssl

![Comprobación de módulos (falta headers)](../images/node-modulos-apache.png)

![Módulo rewrite](../images/node-a2enmod-rewrite.png)

Sitio virtual (sin `DocumentRoot`, Apache2 no sirve ficheros):

    sudo nano /etc/apache2/sites-available/inventariominecraft.conf

Contenido:

    <VirtualHost *:80>
        ServerName casa-inventariominecraft.moisesadomcru.ieslossauces.es
        ServerAlias clase-inventariominecraft.moisesadomcru.ieslossauces.es

        # Todo lo que llega por HTTP se redirige a HTTPS con el mismo nombre con el que se ha entrado
        RewriteEngine On
        RewriteRule ^(.*)$ https://%{HTTP_HOST}$1 [R=301,L]

        ErrorLog ${APACHE_LOG_DIR}/inventariominecraft-error.log
        CustomLog ${APACHE_LOG_DIR}/inventariominecraft-access.log combined
    </VirtualHost>

    <VirtualHost *:443>
        ServerName casa-inventariominecraft.moisesadomcru.ieslossauces.es
        ServerAlias clase-inventariominecraft.moisesadomcru.ieslossauces.es

        SSLEngine on
        SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
        SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key

        # Proxy inverso: Apache reenvía todas las peticiones a la app de Node
        ProxyRequests Off
        ProxyPreserveHost On
        RequestHeader set X-Forwarded-Proto "https"
        ProxyPass / http://127.0.0.1:3000/
        ProxyPassReverse / http://127.0.0.1:3000/

        ErrorLog ${APACHE_LOG_DIR}/inventariominecraft-ssl-error.log
        CustomLog ${APACHE_LOG_DIR}/inventariominecraft-ssl-access.log combined
    </VirtualHost>

![Sitio virtual inventariominecraft.conf](../images/node-sitio-virtual-proxy.png)

| Directiva | Función |
|---|---|
| `ProxyRequests Off` | Proxy **inverso**, no directo. Evita un *open proxy* que dejaría navegar por Internet a través del servidor. |
| `ProxyPass` | Reenvía todas las peticiones del sitio a Node.js. |
| `ProxyPassReverse` | Reescribe las redirecciones de Node.js para que el navegador nunca vea `127.0.0.1:3000`. |
| `ProxyPreserveHost On` | Node.js recibe la cabecera `Host` original. |
| `RequestHeader set X-Forwarded-Proto "https"` | Avisa a Node.js de que el cliente entró por HTTPS. Apache2 añade además `X-Forwarded-For` con la IP real del cliente. |
| `RewriteRule ... %{HTTP_HOST}` | Redirige a HTTPS conservando el nombre (`casa-` o `clase-`). |

Activar y comprobar:

    sudo a2ensite inventariominecraft.conf
    sudo apache2ctl configtest
    sudo systemctl restart apache2
    sudo apache2ctl -S | grep inventario

![configtest y sitio en los puertos 80 y 443](../images/node-configtest-sitio.png)

Si `configtest` da `Invalid command 'RequestHeader'`, falta el módulo `headers`.

### 11.6. Servicio systemd

Para que Node.js arranque con el servidor, se reinicie si falla y no dependa de una terminal abierta:

    which node
    sudo nano /etc/systemd/system/inventariominecraft.service

Contenido:

    [Unit]
    Description=Inventario de Minecraft (Node.js detras del proxy inverso de Apache)
    After=network.target

    [Service]
    Type=simple
    User=operadorweb
    Group=www-data
    WorkingDirectory=/var/www/node/inventarioMinecraft
    Environment=NODE_ENV=production
    Environment=PORT=3000
    ExecStart=/usr/bin/node server.js
    Restart=on-failure

    [Install]
    WantedBy=multi-user.target

![Fichero inventariominecraft.service](../images/node-servicio-systemd.png)

- `User=operadorweb`: Node.js se ejecuta sin privilegios, no como `root`, y puede escribir `inventario.json`.
- `Environment=NODE_ENV=production`: fija el modo, como el campo "Modo de la aplicación" de Plesk.
- `Restart=on-failure`: si la aplicación se cae, `systemd` la vuelve a arrancar.
- `WantedBy=multi-user.target`: arranca al encender el servidor.

Activar y arrancar:

    sudo systemctl daemon-reload
    sudo systemctl enable --now inventariominecraft
    sudo systemctl status inventariominecraft --no-pager

![Servicio activo en modo production](../images/node-systemctl-status.png)

Debe mostrar `enabled` y `active (running)`. Sin `--no-pager`, la salida se abre en el paginador `less` (salir con `q`).

| Comando | Uso |
|---|---|
| `sudo systemctl restart inventariominecraft` | Reiniciar tras cambiar el código. |
| `sudo systemctl stop inventariominecraft` | Parar (por ejemplo, para trabajar con `npm run dev`). |
| `sudo systemctl start inventariominecraft` | Arrancar. |
| `sudo journalctl -u inventariominecraft -f` | Ver en directo los `console.log` de la aplicación. |

El servicio y `npm run dev` usan el mismo puerto: si se arrancan a la vez, Node.js da `EADDRINUSE`. Para desarrollar: `stop` del servicio, `npm run dev` y, al terminar, `start`.

### 11.7. Comprobaciones

| Prueba | Resultado esperado |
|---|---|
| `http://casa-inventariominecraft.moisesadomcru.ieslossauces.es` | `301` a `https://` con el mismo nombre. |
| `https://casa-inventariominecraft.moisesadomcru.ieslossauces.es/inventario` | `200`, con `Server: Apache` y el `Content-Type` puesto por `server.js`. |
| `curl.exe -m 5 http://192.168.1.100:3000/` | Sin respuesta: Node.js no está expuesto. |
| Cerrar todas las terminales o `sudo reboot` | La aplicación sigue funcionando gracias a `systemd`. |

![Inventario a través del proxy inverso](../images/node-navegador-inventario.png)

![Peticiones recibidas por Node.js desde Apache2](../images/node-peticiones-proxy.png)

`curl -I` responde `404` porque envía una petición `HEAD` y la aplicación solo atiende `GET` y `POST`.

---

Autor: Moises Dominguez Cruz
