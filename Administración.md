# Administración de Reporta  
## Como hacer cambios en las categorías  
Las categorías son taxonomías dentro de la estructura de reporta. La edición de las categorías se reliza a través del panel [Categories](https://reportaciudad.org/admin/structure/taxonomy/categories). Las categorías se encuentran en árbol, por lo que iran desde la principal a las ramas de cada una según corresponda.  
El cuarto nivel de categorías define las opciones de los reportes, por lo que toda categoría de nivel 3 que tenga "hijes" será tomada como categoría para reporte y aparecerá dentro de las opciones.  
Otra forma de que las categorías ingresen a las opciones de reportes/relevamientos sin tener subcategorías de nivel 4 (caso de los relevamientos) es que se defina el parámetro x-data de la categoría (ej: (https://reportaciudad.org/taxonomy/term/140/edit)) que indica la ruta relativa al contenido que se quiera crear (para lo cual el usuario deberá tener permisos para crear contenidos de ese tipo).  
Se creó además una vista de administración de categorías: https://reportaciudad.org/administracion-de-categorias accesible a las organizaciones, moderadores y editores.
## Como agregar y visualizar capas de datos
Las capas de datos se incorporan en el sitio mediante el tipo de contenido creado a tales fines "Capas de datos". Para visualizar la capa de datos en el mapa que se quiera será necesario levantarlo en la vista de dicho mapa, el cual podrá ser filtrado por la categoría que se está visualizando al agregar dicha categoría a la capa de datos de ser necesario.
Por ejemplo en el caso de la página de inicio se creó una vista para la visualización de los datos que se quieren mostrar: https://reportaciudad.org/admin/structure/views/view/inicio/edit/page  
## Como enviar/ ajustar notificaciones  
Las notificaciones que se envian a las personas encargadas de la gestión de los resportes se incican en los capos de cada categoría destinados a tales fines. El funcionamiento de dichas notificaciones se realiza a través de reglas configurables en el sistema: (https://reportaciudad.org/admin/config/workflow/rules), donde además se definen otras reglas de trabajo.
## Adminstración de usuarios
Los usuarios se administran desde la interfaz de Drupal https://reportaciudad.org/admin/people
### Crear vistas de usuarios
Los usuarios, al igual que casi todas las entidades de Drupal pueden ser filtrados por sus propiedades y visualizados de diferentes maneras desde las vistas.