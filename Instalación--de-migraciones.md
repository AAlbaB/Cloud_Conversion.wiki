# Pasos para la migración de la aplicación WEB a la nube pública
En los siguientes pasos se encontrara el detalle de los pasos a seguir para que cada una de las instancias y recursos usados en GCP funcionen adecuadamente.

**Nota:** Para visualizar correctamente el código de la aplicación, se debe visualizar el repositorio en el [Tag V.2.0](https://github.com/AAlbaB/Cloud_Conversion/tree/V.2.0)

## SQL CLOUD
1. Se crea una instancia de Cloud SQL **postgres-g4563** con la siguientes características:
- CPU virtuales: 2
- Memoria: 8 GB
- Almacenamiento de SSD: 100 GB
2. Al terminar de crear la instancia, nos conectamos a ella con el siguiente comando: `gcloud sql connect postgres-g4563 --user=postgres`, la contraseña que pide es la que ingresamos para crear la instancia. miso3465
3. Creamos la nueva base de datos: `create database pruebas;`
4. La conexión a la base de datos es: `postgresql://postgres:miso3456@34.69.148.169:5432/pruebas`
5. "Importante" se debe habilitar la conexión a cualquier IP: `0.0.0.0/0`
6. En la consola de PostgreSQL posible realizar operaciones mediante sentencias tipo SQL


## NFS
### Server
1. Se crea una nueva instancia  **file-server** con las siguientes características: 
- Tipo de máquina: f1-micro
- Plataforma de CPU Intel Haswell
- Numero CPUs: 1
- Almacenamiento: 10 GB
- Memoria Ram: 614 MiB

2. Conectamos a la instancia NFS con: `gcloud compute ssh file-server`
3. Nos solicita frase de seguridad ssh misouniandes, se debe conectar a us-central1-a, asi que damos n.
4. Actualizamos los paquete de linux con: sudo apt update
5. Instalamos kernel NFS: sudo apt install nfs-kernel-server nfs-common
6. Activamos el servidor NFS y comprobamos su estado con los siguientes comandos: 
- `sudo systemctl enable --now nfs-kernel-server.service`
- `sudo systemctl status nfs-kernel-server.service`
7. Creamos el directorio compartido y eliminamos la propiedad con los siguientes comandos:
- `sudo mkdir -p /srv/{originales,convertido}`
- `sudo chown -R nobody:nogroup /srv/{originales,convertido}`
8. Agregamos las siguientes lineas al archivos `/etc/exports`
- `/srv/originales *(rw,sync,no_subtree_check,root_squash)`
- `/srv/convertido *(rw,sync,no_subtree_check,root_squash)`
9.  Ejecutamos: `sudo exportfs -a`
10. Ejecutamos: `sudo systemctl restart nfs-kernel-server`
11. Ejecutamos: `sudo ufw allow from 0.0.0.0/0 to any port nfs`, en caso de no tener instalada ufw instalarla mediante el comando `sudo apt install ufw`
12. Ejecutamos: `sudo ufw reload`
13. Ejecutamos `sudo ufw status` para revisar  el estado de ufw y si los permisos fueron agregados 14. Ejecutamos `sudo chmod ugo+rwx /srv/{originales,convertido}` para dar permiso de escritura a los directorios

### Cliente
15. Instalamos la libreria nfs: `sudo apt install nfs-common -y`
16. Asignamos los directorios compartidos con nfs mendiante los siguientes commandos:
- `sudo mount -t nfs 10.128.0.7:/srv/convertido /home/andres_tl172/Cloud_Conversion/Backend/files/convertido`
- `sudo mount -t nfs 10.128.0.7:/srv/originales /home/andres_tl172/Cloud_Conversion/Backend/files/originales`
17. Verificamos la lista de archivos del sistema compartidos mediante: `sudo df -h`


## Worker
1. Se  crea una nueva instancia **worker** con las siguientes características:
- Tipo de máquina: f1-micro
- Plataforma de CPU Intel Haswell
- Numero CPUs: 1
- Almacenamiento: 10 GB
- Memoria Ram: 614 MiB
2. Ejecutamos las instalaciones que aparecen el [README](https://github.com/AAlbaB/Cloud_Conversion/blob/V.2.0/README.md)
3. Clonar el repo `https://github.com/AAlbaB/Cloud_Conversion` y pararse en Backend
4. Instalar el entorno virtual y activarlo mediante los siguiente comandos:
- `python3 -m venv venv`
- `source venv/bin/activate`
5. Instalar los requirements: `pip install -r requirements.txt`
6. Se debe permitir que REDIS reciba tareas de otras instancias, por ello se debe realizar las siguientes configuraciones:
- Editar el siguiente archivo: `sudo nano /etc/redis/redis.conf`
- Se debe modificar: `bind 127.0.0.1` y cambiar por: `bind 0.0.0.0`
- Se debe modificar: `protected-mode no`
7. En el caso del worker, redis debe estar escuchando en `redis://localhost:6379/0`
8. Ejecutar celery con: `celery -A tareas worker -B -l info` 

## Web Server
1. Se crear una nueva instancia **web-server** con las siguientes características:
- Tipo de máquina: f1-micro
- Plataforma de CPU Intel Haswell
- Numero CPUs: 1
- Almacenamiento: 10 GB
- Memoria Ram: 614 MiB

2. Ejecutamos las instalaciones que aparecen el [README](https://github.com/AAlbaB/Cloud_Conversion/blob/V.2.0/README.md)
3. Clonar el repo `https://github.com/AAlbaB/Cloud_Conversion` y pararse en Backend
4. Instalar el entorno virtual y activarlo mediante los siguiente comandos:
- `python3 -m venv venv`
- `source venv/bin/activate`
5. Instalar los requirements: `pip install -r requirements.txt`
6. configuramos Gunicorn 
7. Verificamos que funcione gunicornor:  `gunicorn --bind 0.0.0.0:5000 wsgi:app`
8. Desactivar el entorno virtual mediante: `deactivate`
9. Crear un archivo con extension .service dentro del directorio /etc/systemd/system:
`sudo nano /etc/systemd/system/app.service`

![service](https://user-images.githubusercontent.com/98656871/199073270-91473328-1703-428e-808d-b67e63164736.png)

10. Habilitamos la app y verificamos su estado mediante los siguientes comandos  
- `sudo systemctl start app`
- `sudo systemctl enable app`
- `sudo systemctl status app`
7. Instalar el servidor proxy nginx y verificamos su estado mediante los comandos:
- `sudo apt install nginx`
- `sudo systemctl status nginx`
8. Instalar el ufw: `sudo apt install ufw`
9. Configurar para permitir que el  corta fuego se ejecute: `sudo ufw allow 5000`
10. Crear un nuevo archivo de configuración en el directorio sites-available de Nginx, llamado app
`sudo nano /etc/nginx/sites-available/app` 

![3](https://user-images.githubusercontent.com/98656871/199073695-5d3d1f26-cef0-4803-af58-e5828d41dfbc.png)

11. Ejecutamos `sudo ln -s /etc/nginx/sites-available/app /etc/nginx/sites-enabled`
12. Reiniciamos Nginx `sudo systemctl restart nginx`
13. Ejecutamos los siguientes comandos 
- `sudo ufw delete allow 5000`
- `sudo ufw allow 'Nginx Full'`