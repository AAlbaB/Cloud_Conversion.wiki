# Pasos para el escalamiento del Web Server a GCP
En los siguientes pasos se encontrara el detalle de los pasos a seguir para que cada una de las instancias y recursos usados en GCP funcionen adecuadamente.

**Nota:** Para visualizar correctamente el código de la aplicación, se debe visualizar el repositorio en el [Tag V.3.0](https://github.com/AAlbaB/Cloud_Conversion/tree/V.3.0)

## Cloud SQL
1. Se crea una instancia de Cloud SQL **postgres-8705** con las siguientes características:
- CPU virtuales: 2
- Memoria: 8 GB
- Almacenamiento de SSD: 100 GB
2. Al terminar de crear la instancia, nos conectamos a ella con el siguiente comando: `gcloud sql connect postgres-8705 --user=postgres`, la contraseña que pide es la que ingresamos para crear la instancia: miso123
3. Creamos la nueva base de datos: `create database misonube`
4. La conexión a la base de datos es: `postgresql://postgres:miso123@34.70.175.56:5432/misonube `
5. **Importante**: se debe habilitar la conexión a cualquier ip: `0.0.0.0/0`
6. En la consola de PostgreSQL es posible realizar operaciones mediante sentencias tipo SQL

## Cloud storage
1. Se crea un nuevo bucket **misonube** para almacenar los archivos originales y convertidos de la aplicación:
- Location: us-central1
- Storage class: Estándar
- Acceso público por internet
- Sin protección
2. Dentro del bucket hay dos carpetas: convertido y originales para almacenar los archivos correspondientes
3. La sincronización y modificaciones pertinentes para que se almacenen archivos, están implícitamente en el código de la aplicación

## Firewall rules
1. Se creo la regla **default-allow-http** con las siguientes características:
- Name: default-allow-http
- Priority: 1000
- Target tags: http-server
- Ip ranges: 0.0.0.0/0
- Protocols and port: all

2. Se creo la regla **default-allow-https** con las siguientes características:
- Name: default-allow-https
- Priority: 1000
- Target tags: https-server
- Ip ranges: 0.0.0.0/0
- Protocols and port: all

## Worker
1. Se crea una nueva instancia **worker-cloud** con las siguientes características:
- Region: us-central1 y Zone: us-central1-a
- Tipo de máquina: f1-micro
- Plataforma de CPU Intel Haswell
- Numero CPUs: 1
- Almacenamiento: 10 GB
- Memoria Ram: 614 MiB
- Para Firewalls se debe habilitar: Allow HTTP traffic y Allow HTTPS traffic
- Network tags agregar: http-server y https-server
- En la sección Access scopes: Seleccionar **Set Access for each API** y habilitar manualmente todo.
2. Ejecutamos las instalaciones que aparecen el [README.](https://github.com/AAlbaB/Cloud_Conversion/blob/V.3.0/README.md)
3. Clonar el repo ` git clone https://github.com/AAlbaB/Cloud_Conversion` y escribir el comando `cd Cloud_Conversion/Backend`
4. Instalar el entorno virtual y activarlo mediante los siguientes comandos:
- `python3 -m venv venv`
- `source venv/bin/activate`
5. Instalar los requirements: `pip install -r requirements.txt`
6. Se debe permitir que REDIS reciba tareas de otras instancias, por ello se debe realizar las siguientes configuraciones:
- Editar el siguiente archivo: `sudo nano /etc/redis/redis.conf`
- Se debe modificar: `bind 127.0.0.1` y cambiar por: `bind 0.0.0.0`
- Se debe modificar: `protected-mode no`
7. En el caso del worker, redis debe estar escuchando en `redis://localhost:6379/0`
8. Ejecutar celery con: `celery -A tareas worker -B -l info` 

## Instance template
Se crea la plantilla de instancia **instance-template-misonube**, para que sirva como referencia, cuando el Web Server vaya a escalar:
- Region: us-central1 y Zone: us-central1-a
- Tipo de máquina: f1-micro
- Plataforma de CPU Intel Haswell
- Numero CPUs: 1
- Almacenamiento: 10 GB
- Memoria Ram: 614 MiB
- Para Firewalls se debe habilitar: Allow HTTP traffic y Allow HTTPS traffic
- Network tags agregar: http-server y https-server
- En la sección Access scopes: Seleccionar **Set Access for each API** y habilitar manualmente todo.
- En la sección Management, Automation, se debe colocar el Script para la creación y configuración automática del Web Server, el cual se puede visualizar [AQUI](https://github.com/AAlbaB/Cloud_Conversion/blob/V.3.0/Scripts/instancia.sh)

## Instance Group
Se crea el grupo de instancias **instance-group-misouniandes**:
- Se selecciona en Instance templete, la plantilla de instancias creada anteriormente
- Se selecciona Single Zone, Region: us-central1 y Zone: us-central1-a
- Para el Autoscaling seleccionamos: Autoscaling mode: On add and remove instances to the group, Mínimo de Instancias 2 y Máximo de instancias 3.
- En Autoscaling metrics seleccionamos: CPU utilization: 60% (Default).
- Cool down period: 600 segundos, este valor lo establecimos alto debido a que nos dimos cuenta de que tarda alrededor de 8 minutos instalar por completo una sola instancia, entonces le damos un tiempo más alto para permitir que se configure correctamente la instancia

## Load balancing
Se crea un balanceador de cargas **http-lb**:
1. Seleccionamos HTTP load balancing: From Internet to my VMs or serverless services y Global HTTP(S) Load Balancer
2. Configuramos el Backend **htt-backend**, seleccionamos por Instance group y seleccionamos el grupo creado anteriormente, colocamos el puerto 8080 y maxium RPS 50%, los demás valores por defecto.
3. Importante que al backend se le asigne un health checks **http-basic-check** con protocolo TCP, puerto 80, intervalo de 5 segundos, timeout 5 segundos, healthy threshold 2 y unhealthy threshold 3.
4. Para la configuración del Frontend, se agregan dos, una para IPv4 y otra para IPv6 con valores predeterminados en el puerto 80.

## Cloud monitoring
1. Para el monitoreo de las instancias, se activo Comprobación del tiempo de funcionamiento para las instancias que permanecen activas para verificar su debido funcionamiento, así como una alerta por correo electrónico en caso de que se requiera enviar información de una posible falla.
2. Por otro lado, se creó un Dasboard **Instance Monitoring** el cual nos da una idea de cómo se están utilizando las diferentes instancias que se crean o están activas para verificar su comportamiento.
![image](https://user-images.githubusercontent.com/98713358/201498959-118b6517-04ce-46ea-92a9-a6946d09ec05.png)
3. También hay un Dashboard para verificar el procesamiento que tiene el Cloud SQL.
![image](https://user-images.githubusercontent.com/98713358/201498997-c7a935bd-675c-4507-b8ce-35f4b755e097.png)
