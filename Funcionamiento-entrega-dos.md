## API para la aplicación Cloud Conversion
1. La API se puede utilizar en cualquier aplicación o manejador de APIs, se sugiere la utilización de POSTMAN. <br>
2. La API se encuentra desplegada en una instacia de GCP la cual se debe acceder mediante la URL: ```http://34.70.98.80```

## Comandos y Consultas desde la API
1. Creación de un usuario: POST ```/api/auth/signup```
2. Ingreso de usuario: POST ```/api/auth/login```
3. Ver todas las tareas de un usuario: GET ```/api/tasks```
4. Crear una tarea de un usuario: POST ```/api/tasks```
5. Ver una tarea específica: GET ```/api/tasks/<int:id_task>```
6. Actualizar una tarea específica: PUT ```/api/tasks/<int:id_task>```
7. Eliminar una tarea específica: DELETE ```/api/tasks/<int:id_task>```
8. Descargar un archivo GET ```/api/files/<string:fileName>```
9. Para obtener mayor información ver [Collections](https://github.com/AAlbaB/Cloud_Conversion/blob/main/Collections/Coleccion_Gupo18.postman_collection.json) y [Entornos](https://github.com/AAlbaB/Cloud_Conversion/blob/main/Collections/My%20Workspace.postman_globals.json)