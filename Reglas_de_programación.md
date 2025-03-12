# Templates

* Todos los templates deben extender de base.html

* Usar {% include %} para componentes reutilizables (ejemplo: base.html).

* Siempre usar {% static %} para archivos estáticos.

# Modelos

* Se deben usar validaciones básicas como 'choices' o 'default'.

* Todas las tablas deben tener una única clase 'Model' asociada.

# Vistas

* Usar vistas basadas en clases (Class-Based Views) siempre que sea posible.

* Si se usa una vista basada en funciones, siempre debe recibir request y devolver HttpResponse.

* Todas las vistas que devuelvan templates deben pasar el contexto correctamente con context_object_name.

* Si una vista maneja formularios, se debe usar ModelForm y validaciones en form_valid().

# Rutas

* Cada aplicación debe tener su propio urls.py, no definir todo en el urls.py principal.

* Si se tienen archivos estáticos, estos deben estar ubicados dentro una carpeta con el nombre 'static'.
