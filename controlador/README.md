\# Controlador



La capa Controlador será la encargada de recibir las acciones realizadas por el usuario, comunicarse con el Modelo y decidir qué Vista mostrar según el resultado.



\## Acciones principales



\### Registrar beneficiario

Recibe los datos ingresados en el formulario de registro, solicita al Modelo que los valide y guarde, y muestra el listado actualizado de beneficiarios o un mensaje de error.



\### Registrar encargado

Recibe los datos del encargado, solicita al Modelo que valide y guarde la información, y muestra la información actualizada o un mensaje de error.



\### Iniciar sesión

Recibe el nombre de usuario y la contraseña, consulta al Modelo para comprobar si los datos son correctos y muestra el panel principal o un mensaje de error.



\### Consultar beneficiarios

Recibe la solicitud del usuario, pide al Modelo la información de los beneficiarios registrados y muestra el listado de beneficiarios en la Vista.

