## Operaciones CRUD de tareas — Sesión 10
En esta sesión incorporé las operaciones POST, PATCH y DELETE a TaskFlow para practicar la creación, edición y eliminación de tareas utilizando una API REST.

### Operaciones implementadas
- POST /todos: permite enviar una nueva tarea con su título, estado inicial y usuario.
- PATCH /todos/:id: permite modificar el título de una tarea existente.
- DELETE /todos/:id: permite solicitar la eliminación de una tarea.

### Funcionamiento
La creación de tareas utiliza el formulario desarrollado en la sesión 9. Al guardar los datos válidos, TaskFlow envía la petición POST y agrega la nueva tarea al listado cuando recibe una respuesta correcta.
Para editar, se abre un diálogo donde puedo modificar el título. La aplicación envía una petición PATCH y actualiza la información cuando la operación finaliza correctamente.
Para eliminar, aparece un diálogo de confirmación con las opciones Cancelar y Eliminar. Si confirmo y la petición DELETE termina correctamente, la tarea desaparece del listado.
La aplicación utiliza mensajes SnackBar para comunicar los resultados de las operaciones y evitar mostrar confirmaciones de éxito cuando ocurre un error.

### Limitación de la API
JSONPlaceholder es una API de práctica que simula las operaciones de escritura. Aunque responde a las peticiones POST, PATCH y DELETE, no guarda los cambios permanentemente.
Por esta razón, al volver a consultar las tareas desde el servidor, pueden reaparecer los datos originales. Las modificaciones se mantienen solamente en el estado local de la aplicación durante la ejecución.

### Resultado
TaskFlow permite practicar las operaciones de creación, consulta, edición y eliminación mediante su arquitectura MVVM, utilizando Service, Repository, ViewModel y Provider.