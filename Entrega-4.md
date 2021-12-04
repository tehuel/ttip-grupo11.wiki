Entrega 4

![Entrega 4](https://github.com/tehuel/ttip-grupo11/blob/main/.github/TTIP-Entrega%204.drawio.png?raw=true)

# Casos de Uso

## Usuario Anónimo

### Ver Recetas

Seleccionando una receta individual, se puede ver el detalle de la misma.

### Buscar Recetas con Ingredientes

Seleccionando ingredientes a partir de un input con sugerencia para autocompletar, se puede iniciar una búsqueda de recetas que contengan alguno de los ingredientes seleccionados.

### Buscar Recetas con Etiquetas

Seleccionando posibles etiquetas a partir de un listado de etiquetas, se puede iniciar una búsqueda de recetas que cumplan con las condiciones definidas por las etiquetas.

### Buscar Recetas por Nombre

Escribiendo directamente parte del nombre de una receta, se puede buscar entre las recetas disponibles. Se suma al resto de criterios de búsqueda.

### Leer Comentarios de Recetas

En la pantalla de detalles de una receta se puede leer el listado de comentarios creados para la misma.

### Registrar Usuario

Completando los datos del formulario se crea un nuevo usuario para la aplicación en la base de datos de usuarios.

### (Actualizado) Iniciar Sesión

Completando los datos de inicio de sesión correctamente se pasa de ser un "usuario anónimo" a ser un "usuario registrado".

El inicio de sesión se persiste en el navegador, para evitar tener que volver a iniviar sesión en cada visita al sitio.

## Usuario Registrado

### Publicar Comentarios

Dentro de la pantalla de detalles de una receta se puede dejar un comentario. Los comentarios son visibles para todos los usuarios de la aplicación.

### (Nuevo) Publicar Recetas

Después de iniciar sesión aparece un botón nuevo en la barra de navegación principal con la opción de 'Crear Receta'. Accediendo a esta opción se habilita un formulario para completar todos los datos de una nueva receta.

### (Nuevo) Editar Recetas (propias)

Dentro de la pantalla de detalles de una receta aparece una opción para editar la receta. Esta opción habilita un formulario para editar los datos de la receta. Dentro de este formulario se puede confirmar o cancelar la edición. 

### (Nuevo) Eliminar Recetas (propias)

Dentro de la pantalla de detalles de una receta aparece una opción para eliminar la receta. La acción de eliminar impacta inmediatamente, sin confirmación previa.

### (Nuevo) Calificar Recetas

Dentro de la pantalla de detalles de una receta aparece un gráfico con la calificación de la receta. Si se selecciona un puntaje, aparecen acciones para enviar el puntaje o para cancelar la calificación.

### (Nuevo) Guardar Recetas Como Favoritas

En la pantalla de detalles de una receta (no propia) se puede activar la accion de "Agregar a Favoritas", para que la receta sea guardada en el listado de recetas favoritas del usuario. 

Este listado de recetas favoritas se puede visualizar en el perfil publico del usuario.

### (Nuevo) Editar Perfil

Accediendo al perfil del usuario se puede activar la acción de "Editar Perfil", que permite agregar un nombre y una imagen al perfil publico del usuario.

Estos datos se usan tambien para mostrar como autor de las recetas y comentarios que publique el usuario.

