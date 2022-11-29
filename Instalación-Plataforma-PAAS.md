# Pasos para la migración de una aplicación WEB a una plataforma PAAS en la Nube Pública
En los siguientes pasos se encontrará el detalle de los pasos a seguir para que cada una de las instancias y recursos usados en GCP funcionen adecuadamente.

**Nota:** Para visualizar correctamente el código de la aplicación, se debe visualizar el repositorio en el [Tag V.5.0](https://github.com/AAlbaB/Cloud_Conversion/tree/V.5.0)

## Cloud SQL
La configuración de este servicio se puede visualizar en la entrega [anterior](https://github.com/AAlbaB/Cloud_Conversion/wiki/Instalaci%C3%B3n-escalabilidad-del-Backend#cloud-sql)

## Cloud storage
La configuración de este servicio se puede visualizar en la entrega [anterior](https://github.com/AAlbaB/Cloud_Conversion/wiki/Instalaci%C3%B3n-escalabilidad-del-Backend#cloud-storage)

## Topics Pub/Sub
La configuración de este servicio se puede visualizar en la entrega [anterior](https://github.com/AAlbaB/Cloud_Conversion/wiki/Instalaci%C3%B3n-escalabilidad-del-Backend#topics-pubsub)

## Role Configuration
1. En la sección de IAM & Admin se debe configurar los permisos necesarios de los participantes del proyecto
2. Esta configuración se hace con el fin de que las instancias y configuraciones creadas tengan los permisos adecuados
3. Se debe asignar los siguientes Roles a los participantes:
- Propietario
- Administrador de Service Usage 
- Administrador de Pub/Sub
- Administrador de almacenamiento

## Autentique solicitudes a la API
Esta autenticación y permisos se debe hacer en donde este desplegado la cola de mensajería PUB/SUB, las bases de SQL y NoSQL y almacenamiento de archivos, estos pasos se realizan desde el Cloud Shell de GCP:
1. Definir una variable de entorno **PROJECT_ID**: `export PROJECT_ID=utility-subset-367815`, para visualizar todas las variables de entorno: `printenv | less`
2. Cree una cuenta de servicio para acceder a las API de Google Cloud:
~~~
gcloud iam service-accounts create miso-nube \
--display-name "Service Account for App Engine"
~~~

3. Otorgue los permisos adecuados a su nueva cuenta de servicio:
~~~ 
gcloud projects add-iam-policy-binding ${PROJECT_ID} \
--member serviceAccount:miso-nube@${PROJECT_ID}.iam.gserviceaccount.com \
--role roles/owner
~~~

4. Se deben otorgar permisos adicionales a la cuenta anterior para PUB/SUB, Storage y Service Usage, el mismo comando del punto 3 pero se reemplaza por: `--role roles/pubsub.admin`, `--role roles/storage.admin` y `--role roles/serviceusage.serviceUsageAdmin`, u otra alternativa es ingresando a IAM y otorgar los permisos de **Administrador de PUB/SUB**, **Administrador de almacenamiento** y **Administrador de Service Usage**

5. Después de crear su cuenta de servicio, cree una clave para ella:
~~~
gcloud iam service-accounts keys create ~/key.json \
--iam-account miso-nube@${PROJECT_ID}.iam.gserviceaccount.com
~~~
Este comando genera una clave de cuenta de servicio que se almacena en un archivo JSON llamado key.json en su directorio principal.

6. Use la ruta absoluta de la clave generada a fin de determinar una variable de entorno para su clave de cuenta de servicio:<br>
`export GOOGLE_APPLICATION_CREDENTIALS="/home/${USER}/key.json"`

**Nota:** En caso de requerir más aplicaciones de App Engine, se debe tener en cuenta que la llave de acceso **key.json** debe estar en la ruta: `/home/${USER}/Cloud_Conversion/Backend/key.json`. De tener inconvenientes con la autenticación, se debe hacer los pasos del [README](https://github.com/AAlbaB/Cloud_Conversion/blob/V.5.0/README.md#autenticarse-con-gcloud) y colocar en el archivo `key.json` la llave generada.

## Obtener aplicación y ejecutar Localmente
Estos pasos se realizan desde el Cloud Shell de GCP:
1. Se debe verificar la instalación del software que se encuentra en el archivo [README](https://github.com/AAlbaB/Cloud_Conversion/blob/V.5.0/README.md#instalaciones-ubuntu)
2. Se debe obtener el código con: `git clone https://github.com/AAlbaB/Cloud_Conversion.git`
3. Cambiar el directorio a: `cd Cloud_Conversion/Backend`
4. Crea un entorno virtual de python: `python3 -m venv venv`
5. Ingresamos y activamos el entorno virtual: `source venv/bin/activate`
6. Instalamos las dependencias del proyecto desde el requirements: `pip install -r requirements.txt`
7. Para ejecutar de forma local simplemente usamos el comando: `python3 app.py` o `python3 tareas.py`

## Crear App Engine
La app se puede desplegar desde cualquier otro proyecto usando las llaves de accesos creadas anteriormente:
1. Creamos la app con: `gcloud app create` y seleccionamos de región: `us-west4`<br>
**Nota:** Se tiene que tener mucho cuidado en donde se crea la app, ya que una vez creada no es posible cambiar de región y la única forma de editar o borrar la App es borrando todo el proyecto.
2. Debemos estar en la carpeta Backend, y tener el archivo de configuración **app.yaml** y **tareas.yaml** que serán los que tiene las instrucciones para desplegar la app, lo ejecutamos con: `gcloud app deploy ~/Cloud_Conversion/Backend/app.yaml` y `gcloud app deploy ~/Cloud_Conversion/Backend/tareas.yaml`<br>
**Nota:** Para tener más información de los archivos, verificar el código de la [app](https://github.com/AAlbaB/Cloud_Conversion/blob/V.5.0/Backend/app.yaml) y el código del [worker](https://github.com/AAlbaB/Cloud_Conversion/blob/V.5.0/Backend/tareas.yaml), este último utiliza un contenedor [Docker](https://github.com/AAlbaB/Cloud_Conversion/blob/V.5.0/Backend/Dockerfile), debido a que requiere instalaciones adicionales para su funcionamiento.
3. Antes de comenzar a desplegar la aplicación nos muestra un resumen de todo y si está todo bien damos: Y
4. El proceso de despliegue puede tomar algunos minutos
5. Al finalizar con éxito, nos dirá la URL de despliegue de la app. En el caso del Web Service: `https://cloud-conversion-13822.wn.r.appspot.com` y en el caso del Worker: `https://modular-glider-365915.wn.r.appspot.com`. También se puede visualizar con: `gcloud app browse`
6. Las peticiones se deben realizar a la URL del Web Service, debido a que el Worker solo funciona cuando llegan peticiones del Web Service

## Cloud monitoring
1. Para el monitoreo de las instancias, se activo Comprobación del tiempo de funcionamiento para las instancias que permanecen activas para verificar su debido funcionamiento, así como una alerta por correo electrónico en caso de que se requiera enviar información de una posible falla
2. Se puede visualizar el Dasboard **App Engine** el cual nos da una idea de cómo se están utilizando las instancias creadas por el App Engine para el Web Service y el Worker (Las dos primeras corresponden al Web Service y las dos de abajo, al Worker)
![appEngine](https://user-images.githubusercontent.com/98713358/204159831-a051527e-f30f-415e-ab2d-19d466440872.png)

3. Hay un Dashboard para verificar el procesamiento que tiene el Cloud SQL
![SQL](https://user-images.githubusercontent.com/98713358/204160318-46a97da3-f0d4-4258-a87e-332578eb6917.png)

4. Hay un Dashboard para el comportamiento y uso del Bucket
![Bucket](https://user-images.githubusercontent.com/98713358/204160509-be5ccdbb-db51-4ac9-8314-edd46f68510a.png)

5. Hay un Dashboard para el comportamiento y uso del PUB/SUB
![PubSub](https://user-images.githubusercontent.com/98713358/204160653-a3fff983-a9ea-4a85-a123-374ff398fb6e.png)


