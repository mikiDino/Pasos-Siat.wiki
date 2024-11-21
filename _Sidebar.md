# Creación de Módulo en Laravel

Para crear un módulo en Laravel, sigue los pasos que se detallan a continuación. Asegúrate de adaptar los ejemplos a las necesidades específicas de tu sistema.

## 1. Creación del Módulo

Para crear un módulo en Laravel, puedes utilizar un paquete como **nWidart/laravel-modules** que facilita la creación y gestión de módulos. Si aún no lo has instalado, puedes hacerlo ejecutando el siguiente comando:

```bash
composer require nwidart/laravel-modules
```

## 2. Archivo de Configuración

Dentro del nuevo módulo que creaste, abre el archivo de configuración ubicado en:

Restaurant/Config/config.php


Agrega las siguientes configuraciones:

```php
return [
    'nombre' => 'Restaurant',
    'versión_módulo' => '1.0'
];
```
## 3. Responsable del Tratamiento de Datos
Crea un controlador con el nombre DataController. Este controlador será el principal para interactuar con el POS y tendrá diversos propósitos, como se describe a continuación.

Agregar nuevo permiso relacionado con los módulos
En el DataController, agrega la función user_permissions() que devuelve una matriz multidimensional con los permisos del módulo. Cada permiso debe contener las claves valor, etiqueta, y predeterminado, donde:

valor: El nombre del permiso (cadena).
etiqueta: La etiqueta del permiso (cadena).
predeterminado: Estado predeterminado del permiso (booleano).
Ejemplo:

```php
[
    ['value' => 'restaurant.create', 'label' => __('restaurant::lang.add'), 'default' => false],
    ['value' => 'restaurant.update', 'label' => __('restaurant::lang.edit'), 'default' => false]
]
```
Agregar migraciones para los permisos
Crea las migraciones necesarias para crear los permisos del módulo.

## 4. Agregar Menú desde Módulos
En el DataController, crea la función modifyAdminMenu() que devolverá el menú en el siguiente formato:

```php
Menu::modify('admin-sidebar-menu', function ($menu) {
    $menu->dropdown("Etiqueta", function ($sub) {
        $sub->url(action('AnyController@index'), "Etiqueta", ['icon' => 'fa fa-list', 'active' => "condiciones para activar el menú"]);
    });
});
```
Añadir middleware "AdminSidebarMenu" en las rutas
Asegúrate de añadir el middleware AdminSidebarMenu en las rutas correspondientes.

## 5. Agregar Nuevos Módulos de Taxonomía o Categoría
En el DataController, define la función addTaxonomies() que devuelva una matriz con la estructura de las taxonomías. Ejemplo:

```php
return [
    'hrm_department' => [
        'heading' => __('restaurant::lang.departments'),
        'sub_heading' => __('restaurant::lang.manage_departments'),
        'enable_taxonomy_code' => true,
        'taxonomy_code_label' => __('restaurant::lang.department_id'),
        'taxonomy_code_help_text' => __('restaurant::lang.department_code_help'),
        'enable_sub_taxonomy' => false
    ]
];
```
Agrega la taxonomía al menú con el parámetro de URL tipo de taxonomía. Ejemplo:

$sub->url(action('TaxonomyController@index') . '?type=hrm_department', __('restaurant::lang.departments'), ['icon' => 'fa fa-tags', 'active' => request()->get('type') == 'hrm_department']);
6. Analizando Notificaciones Relacionadas con los Módulos
Define la función parse_notification($notification) en el DataController para analizar las notificaciones. Esta función debe recibir una instancia de notificación y devolver los datos de la notificación formateados como una matriz.

Ejemplo:

```php
if ($notification->type == 'Modules\Restaurant\Notifications\DocumentShareNotification') {
    $notification_data = [
        'msg' => 'Se ha compartido un documento',
        'icon_class' => 'fa fa-envelope-open',
        'link' => action('\Modules\Restaurant\Http\Controllers\DocumentController@index'),
        'read_at' => $notification->read_at,
        'created_at' => $notification->created_at->diffForHumans()
    ];
}
```
Nota: Para mostrar una notificación, debes guardarla en la base de datos utilizando el método toDatabase() en la clase de notificación.

## 7. Guardar el Archivo

Una vez que hayas copiado y pegado este contenido en el archivo de tu repositorio de GitHub, simplemente guarda los cambios. Este archivo debe tener la extensión `.md` para que se interprete como un archivo de Markdown. 

Recuerda que Markdown permite agregar enlaces, imágenes, encabezados, listas y más, lo que facilita la documentación de tu proyecto en GitHub.





