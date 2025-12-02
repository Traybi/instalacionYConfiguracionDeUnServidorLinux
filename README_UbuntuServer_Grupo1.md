
# Montando un Servidor Web con Ubuntu Por: GRUPO1 Mario Gonzalez - Diego Huamanchumo - Pablo Sejas


Este documento resume los pasos basicos para la instalacion y configuracion de un **servidor web en Ubuntu Server**, accediendo de forma remota via SSH.  

## Tecnologias a implementar  
- **SSH**  Acceso remoto al servidor  
- **Apache2**  Servidor web  
- **MySQL/MariaDB**  Sistema gestor de bases de datos  
- **FTP (vsftpd)**  Transferencia de archivos  
- **PHP**  Lenguaje para aplicaciones dinamicas  

Herramientas recomendadas para instalacion previa en el cliente:  
- **CMD / PowerShell**  conexion SSH  
- **Workbench**  gestion de bases de datos  
- **VS Code con extension SSH**  desarrollo en remoto  
- **FileZilla**  transferencia de archivos  

---

## Pasos de instalacion:

### Descargar ISO de Ubuntu server de la web oficial de ubuntu ->https://ubuntu.com/download/server/thank-you?version=24.04.3&architecture=amd64&lts=true

### Elegir un virtualizador como https://www.vmware.com/ u (https://www.virtualbox.org/), en nuestro caso elegimos VirtualBox y creamos la maquina.

### 1. Conexión SSH  
```bash
sudo apt install ssh
ssh usuario@IP_del_servidor
```

### 2. Instalar Apache2  
```bash
sudo apt install apache2
```
- Responde en el puerto **80**.  
- Archivos web se alojan en: `/var/www/html/`  

### 3. Instalar y configurar MySQL  
```bash
sudo apt install mysql-server
sudo mysql_secure_installation
```
- Configurar contrasenia de root.  (En nuestro caso "Abcd1234")
- Eliminar usuarios anonimos.  
- Deshabilitar root remoto.  
- Eliminar base de datos de prueba.  

Editar archivo de configuracion para conexion remota:  
```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
# bind-address = 0.0.0.0
sudo systemctl restart mysql
```

#### Creacion de usuarios y permisos:
```sql
CREATE USER 'usuario'@'%' IDENTIFIED BY 'Contraseña123@';
GRANT ALL PRIVILEGES ON *.* TO 'usuario'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

#### Politicas de contrasenias  
- LOW = 0  
- MEDIUM = 1 (recomendada, nosotros elegimos esta)  
- STRONG = 2  

```sql
SET GLOBAL validate_password.policy=MEDIUM;
```

### 4. Instalar y configurar FTP (vsftpd)  
```bash
sudo apt install vsftpd
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf_old
sudo nano /etc/vsftpd.conf
```

Configuracion basica:
```
anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES
pasv_enable=YES
pasv_min_port=10000
pasv_max_port=10100
```

Abrir puertos en firewall:
```bash
sudo ufw allow from any to any port 20,21,10000:10100 proto tcp
sudo systemctl restart vsftpd
```

Crear usuario FTP con acceso a la carpeta web:
```bash
sudo useradd -m ftpuser
sudo passwd ftpuser
sudo nano /etc/passwd   # cambiar carpeta home a /var/www/html
sudo chmod -R 775 /var/www/html
```

### 5. Instalar PHP  
```bash
sudo apt install php libapache2-mod-php php-mysql php-cli
php -v
```

Prueba de PHP:  
```bash
sudo nano /var/www/html/version.php
```
```php
<?php phpinfo(); ?>
```

Accede en el navegador:  
```
http://IP_DEL_SERVIDOR/version.php
```

### 6. Acceso por SSH desde VS Code  
1. Instalar [Visual Studio Code](https://code.visualstudio.com/Download).  
2. Instalar extension **Remote - SSH**.  
3. Crear conexion:  
```
Host MiServidor
  HostName 192.168.1.75 (sustituir por tu IP)
  User ubuntu (sustituir por tu usuer)
```

---
 Resultado final  
Tras completar todos los pasos:  
- El servidor podra **responder peticiones web (Apache2 + PHP)**.  
- Permite **gestionar bases de datos MySQL** de forma local y remota.  
- Dispone de **acceso FTP seguro** para transferencia de archivos.  
- Es posible administrar y desarrollar directamente desde **VS Code via SSH**.  


#### 7. Resolucion de problemas frecuentes (FAC) 
- si no puedo ver mi IP? >  Sudo apt install net-tools para instalar las herramientas que nos permiten hacer un "ifconfig" para ver cual es nuestra IP, etc...
- si no obtengo IP? > Puede ser porque estoy conectado en modo NAT en lugar de PUENTE, cambiar a puente, sino cambiar el adaptador de red, buscando en nuestro pc anfritión el adapatador que esta usando para poder aseguararnos tener     conexión.
- como puedo ver mi servidor desde mi navegador? > primero buscar la ip de nuestro Ubuntu server y despues copiar y pegarla en la URL de nuestro navegador. 
- como puedo ver el estado de mis puertos? > sudo ufw status


#### 8. Actualizacion y mantenimiento
- sudo apt install net-tools para instalar las herramientas que nos permiten hacer un "ifconfig" para ver cual es nuestra IP, etc...
- sudo apt update && sudo apt upgrade para mantener nuestro servidor actualizado 

Para desinstalar completamente el servidor: 

```bash
sudo systemctl stop apache2
sudo apt remove --purge apache2 apache2-utils apache2-bin apache2.2-common -y
sudo apt autoremove -y
```

#### 9. Creditos y referencias
- Autores: Mario Gonzalez - Diego Huamanchumo - Pablo Sejas
- Fuentes Externas: Materiales asignatura Servicios de Red e Internet de la Universidad Europea, autor Antonio Otero Veiga. 