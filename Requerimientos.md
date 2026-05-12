## Requisitos funcionales

### RF1 - Búsqueda de inmuebles:

El sistema debe permitir a los usuarios buscar inmuebles mediante filtros como tipo de operación (Venta / alquiler), tipo de inmueble y características específicas (cantidad de habitaciones, ubicación y rango de precio).

Actor: Usuario

Prioridad: Must

Criterio de verificación: El sistema debe mostrar únicamente los inmuebles que coincidan con los filtros seleccionados por el usuario y actualizar los resultados en menos de 3 segundos bajo las condiciones normales de uso.


### RF2 - Visualización de propiedades:

El sistema debe permitir al usuario visualizar la información detallada de un inmueble seleccionando, incluyendo galería de imágenes, descripción, precio, requisitos y ubicación geográfica mediante un mapa interactivo.

Actor: Usuario

Prioridad: Must

Criterio de aceptación: El sistema debe mostrar correctamente toda la información asociada al inmueble seleccionado sin omitir campos obligatorios ni presentar errores de carga.


### RF-3 - Postulación a inmuebles:

El sistema debe permitir al usuario confirmar su postulación para adquirir o alquilar  un inmueble y adjuntar la documentación requerida para su evaluación. 

Actor: Usuario

Prioridad: Must

Criterio de aceptación: El sistema debe almacenar correctamente la  confirmación de postulación, los archivos adjuntos asociados al usuario y al inmueble seleccionado.

### RF-4 - Gestión de inmuebles:

El sistema debe permitir al administrador registrar, editar  y eliminar inmuebles.
Actor: Administrador

Prioridad: Must

Criterio de aceptación: Los cambios realizados por el administrador deben visualizarse correctamente en el listado de inmuebles disponibles para el usuario.

### RF-5 - Gestión de solicitud de visitas:

El sistema debe permitir al administrador registrar y modificar los días y horarios disponibles para visitas asociadas a cada inmueble. 
Actor: Administrador.

Prioridad: Must

Criterio de aceptación: El sistema debe mostrar únicamente horarios habilitados por el administrador.

### RF-6 - : Gestión de documentación

El sistema debe permitir al administrador visualizar y descargar la documentación enviada por los usuarios para su revisión. 

Actor: Administrador

Prioridad: Must

Criterio de aceptación: El sistema debe permitir acceder y descargar correctamente los archivos asociados a cada postulación sin pérdida de información. 


## Requisitos no funcionales 

### RNF-01: Seguridad 

 El sistema debe proteger la información personal y documentación cargada por los usuarios mediante autenticación segura, almacenamiento cifrado de contraseñas y sanitizar (limpieza de caracteres peligrosos) los contenidos para evitar ataques de inyección de código .

Métrica: Las contraseñas deben almacenarse utilizando algoritmo bcrypt con factor de costo mínimo de 10.

Prioridad: Alta

Método de aceptación: Auditoría de base de datos y revisión de código de autenticación.

### RNF-02: Disponibilidad del sistema 

 El sistema debe mantener una disponibilidad mínima del 99% mensual, excluyendo períodos de mantenimiento programado. 

Métrica: Disponibilidad mensual igual o superior al 99%. 

Prioridad: Alta

Método de aceptación: Monitoreo continuo mediante herramientas de uptime y registros del servidor. 

### RNF-03: Compatibilidad 

El sistema debe funcionar correctamente en los navegadores Google Chrome, Mozilla Firefox y Microsoft Edge en sus últimas dos versiones estables, tanto en sistemas operativos Windows como Android.  

Métrica: Compatibilidad validada en el 100% de las funcionalidades principales del sistema.

Prioridad: Media

Método de aceptación: Pruebas funcionales en distintos navegadores y dispositivos. 


### RNF-04: Usabilidad de la interfaz
  
El sistema debe presentar una interfaz clara e intuitiva que permita a los usuarios completar búsquedas, reservas y postulaciones sin necesidad de capacitación previa.

Métrica: Al menos el 80% de los usuarios debe completar las tareas principales sin asistencia durante pruebas de usabilidad. 

Prioridad: Media

Método de verificación: Pruebas de usabilidad con usuarios finales. 



