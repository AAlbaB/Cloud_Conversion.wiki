## API para la aplicación Cloud_Conversion.
1. La API se puede utilizar en cualquier aplicación o manejador de APIs, se sugiere la utilización de POSTMAN. <br>
2. La API se encuentra instalada y configurada en una máquina virtual (Utilizar Oracle VM VirtualBox 7.0) que se encuentra en el siguiente URL:  <br>
3. Para el funcionamiento de la máquina virtual se debe seguir los pasos que se encuentran en el archivo ```README.md``` en la raíz del proyecto.
4. Los comando y consultas se deben ejecutar con la dirección de la IP expuesta por la máquina virtual, por ejemplo: ```http://192.168.20.102:5000``` (Tener en cuenta que esta IP varia en donde se tenga instalada y configurada la máquina virtual.

## Comandos y Consultas desde la API.
1. Creación de un usuario: POST ```/auth/signup```
2. Ingreso de usuario: POST ```/auth/login```
3. Ver todas las tareas de un usuario: GET ```/api/tasks```
4. Crear una tarea de un usuario: POST ```/api/tasks```
5. Ver una tarea específica: GET ```/api/tasks/<int:id_task>```
6. Actualizar una tarea específica: PUT ```/api/tasks/<int:id_task>```
7. Eliminar una tarea específica: DELETE ```/api/tasks/<int:id_task>```
8. Descargar un archivo GET ```/api/files/<string:fileName>```
9. Para obtener mayor información ver [Collections](https://github.com/AAlbaB/Cloud_Conversion/blob/main/Collections/Coleccion_Gupo18.postman_collection.json)