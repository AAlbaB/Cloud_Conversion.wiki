## API para la aplicación Cloud Conversion
1. La API se puede utilizar en cualquier aplicación o manejador de APIs, se sugiere la utilización de POSTMAN. <br>
2. La API se encuentra desplegada, mediante la configuración de un Grupo de Instancias y un Balanceador de cargas, el cual redirige el flujo de peticiones a las instancias desplegadas. Estas se pueden acceder mediante la IP pública del Balanceador: `https://cloud-conversion-13822.wn.r.appspot.com`

## Comandos y Consultas desde la API
La documentación de las colecciones se puede revisar en la siguiente URL [Colecciones Grupo 18](https://documenter.getpostman.com/view/20261140/2s8YesrBWG)
1. Creación de un usuario: POST ```/api/auth/signup```
2. Ingreso de usuario: POST ```/api/auth/login```
3. Ver todas las tareas de un usuario: GET ```/api/tasks```
4. Crear una tarea de un usuario: POST ```/api/tasks```
5. Ver una tarea específica: GET ```/api/tasks/<int:id_task>```
6. Actualizar una tarea específica: PUT ```/api/tasks/<int:id_task>```
7. Eliminar una tarea específica: DELETE ```/api/tasks/<int:id_task>```
8. Descargar un archivo GET ```/api/files/<string:fileName>```
9. Para obtener mayor información ver [Collections](https://github.com/AAlbaB/Cloud_Conversion/blob/V.5.0/Collections/Coleccion_Gupo18.postman_collection.json) y [Entornos](https://github.com/AAlbaB/Cloud_Conversion/blob/V.5.0/Collections/workspace.postman_globals.json)