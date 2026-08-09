\# Propuesta de Arquitectura MVC

\## Proyecto Guardería Esperanza



El proyecto Guardería Esperanza utilizará el patrón de arquitectura MVC para separar los datos, la interfaz y las acciones del sistema.



\## Modelo



\### Beneficiario

Datos:

\- Nombre completo

\- Fecha de nacimiento

\- Nombre del encargado



Regla de negocio:

\- La fecha de nacimiento no puede ser una fecha futura.



\### Encargado

Datos:

\- Nombre completo

\- Número de teléfono

\- Parentesco con el beneficiario



Regla de negocio:

\- El número de teléfono debe contener 8 dígitos.



\### Usuario

Datos:

\- Nombre de usuario

\- Contraseña

\- Rol



Regla de negocio:

\- Cada usuario debe tener un rol asignado para determinar sus permisos dentro de la aplicación.



\## Vista



Las principales pantallas de la aplicación serán:



\- Pantalla de inicio de sesión.

\- Formulario de registro de beneficiarios.

\- Listado de beneficiarios registrados.

\- Formulario de encargado.

\- Panel principal según el rol del usuario.



\## Controlador



\### Registrar beneficiario

Recibe los datos del formulario, solicita al Modelo que los valide y guarde, y muestra el listado actualizado o un mensaje de error.



\### Registrar encargado

Recibe los datos del encargado, solicita al Modelo que los valide y guarde, y muestra la información actualizada o un mensaje de error.



\### Iniciar sesión

Recibe el nombre de usuario y la contraseña, consulta al Modelo para verificar los datos y muestra el panel principal o un mensaje de error.



\### Consultar beneficiarios

Recibe la solicitud del usuario, pide al Modelo los beneficiarios registrados y muestra el listado correspondiente.



\## Flujo MVC



Vista → Controlador → Modelo → Controlador → Vista



La Vista recibe las acciones del usuario, el Controlador coordina la solicitud, el Modelo procesa los datos y aplica las reglas de negocio, y finalmente el resultado regresa al Controlador para ser mostrado nuevamente en la Vista.

