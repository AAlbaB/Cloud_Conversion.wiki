# Pasos para el escalamiento del Backend (Web Server y Worker)
En los siguientes pasos se encontrará el detalle de los pasos a seguir para que cada una de las instancias y recursos usados en GCP funcionen adecuadamente.

**Nota:** Para visualizar correctamente el código de la aplicación, se debe visualizar el repositorio en el [Tag V.4.0](https://github.com/AAlbaB/Cloud_Conversion/tree/V.4.0)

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

## Topics Pub/Sub
Se crean los topics **register-login** y **task-converter** las cuales serán las encargadas de encolar las tareas relacionadas a cada una:
1. En la sección Pub/Sub, creamos cada una con su nombre respectivo, seleccionamos **Add a default subscription** para que se cree el subscriptor automáticamente y seleccionamos **Google-managed encryption key**
2. El nombre del topic para el register-login quedaría: **projects/utility-subset-367815/topics/register-login** y el subscriptor asociado queda: **projects/utility-subset-367815/subscriptions/register-login-sub**
3. El nombre del topic para el task-converter: **projects/utility-subset-367815/topics/task-converter** y el subscriptor asociado queda: **projects/utility-subset-367815/subscriptions/task-converter-sub**
4. Estos nombres se deben colocar en el archivo .env en la carpeta Backend

## Role Configuration
1. En la sección de IAM & Admin se debe configurar los permisos necesarios de los participantes del proyecto
2. Esta configuración se hace con el fin de que las instancias y configuraciones creadas tengan los permisos adecuados
3. Se debe asignar los siguientes Roles a los participantes:
- Owner
- Pub/Sub Admin 
- Storage Admin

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

## Instance Image
Se creó una imagen de una instancia base, la cual utilizaremos más adelante para que el escalamiento del Web Server y Worker sea más rápido
1. Creamos una nueva instancia **template-instance** con las siguientes características:
- Region: us-central1 y Zone: us-central1-a
- Tipo de máquina: f1-micro
- Plataforma de CPU Intel Haswell
- Numero CPUs: 1
- Almacenamiento: 10 GB
- Memoria Ram: 614 MiB
- En la sección Boot disk, damos en Change, en Public Images buscamos la sección Deletion rule y marcamos **Keep boot disk** y dejamos los demás valores por defecto
- En la sección Access scopes: **Allow full access to all Cloud APIs**
- Para Firewalls se debe habilitar: Allow HTTP traffic y Allow HTTPS traffic
- Network tags agregar: http-server y https-server
- Dejamos los demás valores por defecto y creamos la instancia
2. Al finalizar la creación de la instancia, entramos a ella por SSH
3. Realizamos las instalaciones de todos los paquetes necesarios que se encuentran en el [README](https://github.com/AAlbaB/Cloud_Conversion/blob/V.4.0/README.md)
4. Para verificar que las instalaciones queden correctamente, se recomienda reiniciar la instancia
5. Verificar en las propiedades de la instancia, en la seccion Storage, Boot disk que diga **Keep disk** en When deleting instance
6. Verificado los pasos anteriores, se puede borrar la istancia creada
7. En la sección Storage, Disk de Compute Engine, debería estar el disco de la instancia que creamos
8. Vamos a la Images en Storage y creamos una nueva imagen **template-instance-image**, source Disk y seleccionamos el disco **template-instance** y los demás valores por defecto
9. Se puede borrar el disco de la instancia, la imagen de este disco es suficiente
10. Ya tenemos la imagen base de las instancias que vayamos a escalar para el grupo de instancias del Web Server y del Worker

## Instance template
Se crea la plantilla de instancia para el Web Server **instance-template-webserver** y la plantilla para el worker **instance-templete-worker**:
- Region: us-central1 y Zone: us-central1-a
- Tipo de máquina: f1-micro
- Plataforma de CPU Intel Haswell
- Numero CPUs: 1
- Almacenamiento: 10 GB
- Memoria Ram: 614 MiB
- En Boot disk, vamos a Change, Custum Image y en Image seleccionamos **template-instance-image** la cual creamos en el paso anterior
- En la sección Access scopes: **Allow full access to all Cloud APIs**
- Para Firewalls se debe habilitar: Allow HTTP traffic y Allow HTTPS traffic
- Network tags agregar: http-server y https-server
- En la sección Management, Automation, se debe colocar el Script para la creación y configuración automática del Web Server, el cual se puede visualizar [AQUI](https://github.com/AAlbaB/Cloud_Conversion/blob/V.4.0/Scripts/instancia.sh) y para el caso del worker, se coloca el script del Worker [AQUI](https://github.com/AAlbaB/Cloud_Conversion/blob/V.4.0/Scripts/worker.sh)
- Los demás campos se dejan por defecto

## Instance Group
Se crea el grupo de instancias para el Web Server **instance-group-webserver** y el grupo de instancias para el worker **instance-group-worker**:
- Se selecciona en Instance templete, la plantilla de instancias creada anteriormente
- Se selecciona Single Zone, Region: us-central1 y Zone: us-central1-a
- Para el Autoscaling seleccionamos: Autoscaling mode: On add and remove instances to the group, Mínimo de Instancias 2 y Máximo de instancias 3.
- En Autoscaling metrics seleccionamos: CPU utilization: 60% (Default), para el grupo **instance-group-worker** se configura una nueva métrica: **Cloud Pub/Sub queue**, colocamos en topic y subscription la cola de tareas con la cual vamos a escalar las instancias y configuramos en 300 el número de mensajes para el cual comience a crear nuevas instancias
- Cool down period: 60 segundos, este tiempo es el cual se demora en crear e instalar una nueva instancia hasta que este lista
- En Autohealing, seleccionamos **http-basic-check** creado anteriormente con initial delay en 60 segundos
- Para el **instance-group-webserver**, se debe configurar el puerto **Asignación de puertos**, nombre del puerto: http en el puerto 8080

## Load balancing
Se crea un balanceador de cargas **http-lb-webserver**:
1. Seleccionamos HTTP load balancing: From Internet to my VMs or serverless services y Global HTTP(S) Load Balancer
2. Configuramos el Backend **htt-backend-webserver**, seleccionamos por Instance group y seleccionamos el grupo **instance-group-webserver** , colocamos el puerto 8080 y maxium RPS 50%, los demás valores por defecto.
3. Importante que al backend se le asigne un health checks **http-basic-check** con protocolo TCP, puerto 80, intervalo de 5 segundos, timeout 5 segundos, healthy threshold 2 y unhealthy threshold 3.
4. Para la configuración del Frontend, se agregan dos, una para IPv4 y otra para IPv6 con valores predeterminados en el puerto 80.
5. Los demás valores por defecto y creamos
6. Al terminar de crear el balanceador de cargas podemos ver que nos expone una IP para realizar las peticiones, en este caso `http://34.111.127.4`

## Cloud monitoring
1. Para el monitoreo de las instancias, se activo Comprobación del tiempo de funcionamiento para las instancias que permanecen activas para verificar su debido funcionamiento, así como una alerta por correo electrónico en caso de que se requiera enviar información de una posible falla
2. Por otro lado, se creó un Dasboard **Instance Monitoring** el cual nos da una idea de cómo se están utilizando las diferentes instancias que se crean o están activas para verificar su comportamiento
![Monitoring Instance](https://user-images.githubusercontent.com/98713358/202862529-c291bca1-2e35-4476-b34a-83980c4224b5.png)

3. Hay un Dashboard para verificar el procesamiento que tiene el Cloud SQL
![Memory Instance](https://user-images.githubusercontent.com/98713358/202862551-bf1e7816-7e69-4c2e-8edc-2a643994a85a.png)

4. Hay un Dashboard para el comportamiento y uso del Bucket
![Bucket Monitoring](https://user-images.githubusercontent.com/98713358/202862586-670bc3a8-9565-496e-8b7c-77ed9670e51c.png)

5. Hay un Dashboard para el comportamiento del balanceador de cargas
![Load Balancing](https://user-images.githubusercontent.com/98713358/202862603-3e6aa080-21ab-4327-82f0-79db7cb3c927.png)

6. Hay un Dashboard para el comportamiento y uso del PUB/SUB
![image](https://user-images.githubusercontent.com/98713358/202929976-8cd2f89a-5022-4364-ae3f-075a7e589ff8.png)





