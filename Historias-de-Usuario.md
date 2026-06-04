# Historias de Usuario

## HU-01 | Registro y Autenticación de Usuarios

**Descripción:**
Como usuario visitante de la plataforma, quiero crear una cuenta personal e iniciar sesión de manera segura, para desbloquear las funciones restringidas de postulación y contacto con la inmobiliaria.

**Prioridad:**
Must Have

**Sprint:**
Sprint 2

**Estimación:**
5 SP

**Criterios de Aceptación:**

**CA-01 — Registro exitoso:**
Dado que el visitante ingresa un nombre, correo único y contraseña válida, cuando confirma el formulario, entonces el backend Django cifra la contraseña mediante bcrypt y persiste el registro en MySQL.

**CA-02 — Control de acceso:**
Dado que un usuario no autenticado intenta acceder a la ruta de contacto de una propiedad, cuando el sistema detecta la ausencia de una sesión activa, entonces el frontend de Angular bloquea la navegación y lo redirige al Login.

---

## HU-02 | Búsqueda de Inmuebles (Acceso Público)

**Descripción:**
Como usuario visitante o autenticado, quiero buscar inmuebles utilizando filtros combinados de operación, tipo y precio, para encontrar de forma libre propiedades disponibles que se ajusten a mis necesidades.

**Prioridad:**
Must Have

**Sprint:**
Sprint 2

**Estimación:**
5 SP

**Criterios de Aceptación:**

**CA-01 — Búsqueda exitosa:**
Dado que el usuario selecciona filtros válidos en la pantalla principal, cuando presiona el botón de búsqueda, entonces el sistema procesa la consulta asíncrona y renderiza los resultados en menos de 3 segundos.

**CA-02 — Sin resultados:**
Dado que no existen inmuebles compatibles con los criterios seleccionados, cuando el usuario ejecuta la búsqueda, entonces la interfaz de Angular muestra un mensaje claro indicando que no se encontraron coincidencias.

---

## HU-03 | Visualización de Propiedades

**Descripción:**
Como usuario visitante o autenticado, quiero ver la ficha técnica detallada y la ubicación de un inmueble, para conocer a fondo sus características comerciales y entorno geográfico.

**Prioridad:**
Must Have

**Sprint:**
Sprint 2

**Estimación:**
3 SP

**Criterios de Aceptación:**

**CA-01 — Visualización completa:**
Dado que el usuario selecciona un inmueble del catálogo, cuando accede al detalle de la propiedad, entonces el sistema renderiza la galería de imágenes, descripción, precio, requisitos y activa el mapa interactivo de ubicación geográfica.

---

## HU-04 | Postulación a Inmuebles

**Descripción:**
Como usuario autenticado, quiero enviar un formulario de postulación y adjuntar mis documentos de respaldo, para formalizar mi solicitud de alquiler o compra ante la administración inmobiliaria.

**Prioridad:**
Must Have

**Sprint:**
Sprint 3

**Estimación:**
5 SP

**Criterios de Aceptación:**

**CA-01 — Postulación exitosa:**
Dado que el usuario completó los campos obligatorios del formulario reactivo, cuando adjunta la documentación requerida y confirma el envío, entonces el sistema almacena de forma segura la postulación vinculada a su ID de usuario y al ID del inmueble.

---

## HU-05 | Gestión de Inmuebles (ABM)

**Descripción:**
Como administrador de la inmobiliaria, quiero registrar, editar y dar de baja propiedades en el sistema, para mantener el catálogo digital permanentemente actualizado en tiempo real.

**Prioridad:**
Must Have

**Sprint:**
Sprint 2

**Estimación:**
5 SP

**Criterios de Aceptación:**

**CA-01 — Registro de inmueble:**
Dado que el administrador completa los datos obligatorios del formulario de alta, cuando presiona guardar, entonces el sistema añade el inmueble a la base de datos MySQL y lo incluye en el listado público.

**CA-02 — Edición y baja:**
Dado que existe un inmueble registrado, cuando el administrador modifica sus valores o cambia su estado, entonces el sistema actualiza de inmediato el stock reflejando los cambios en las búsquedas de los clientes.

---

## HU-06 | Gestión de Visitas por Administrador

**Descripción:**
Como administrador de la inmobiliaria, quiero configurar las agendas de horarios disponibles para cada propiedad, para organizar cronológicamente las citas presenciales con los interesados.

**Prioridad:**
Must Have

**Sprint:**
Sprint 3

**Estimación:**
3 SP

**Criterios de Aceptación:**

**CA-01 — Creación de horarios:**
Dado que el administrador selecciona una propiedad específica de la lista, cuando carga los días y rangos horarios habilitados en su panel de gestión.

---

## HU-07 | Revisión de Documentación y Postulaciones

**Descripción:**
Como administrador de la inmobiliaria, quiero visualizar y descargar los archivos digitales adjuntos de los postulantes, para auditar la validez de los requisitos e ingresos antes de aprobar una operación.

**Prioridad:**
Must Have

**Sprint:**
Sprint 3

**Estimación:**
3 SP

**Criterios de Aceptación:**

**CA-01 — Descarga e integridad:**
Dado que el administrador accede al expediente de una postulación entrante, cuando selecciona la opción de descargar archivo, entonces el sistema recupera el documento del servidor y permite su lectura local sin pérdidas de información ni archivos corruptos.

---

## HU-08 | Contacto con la Inmobiliaria

**Descripción:**
Como usuario visitante o autenticado, quiero visualizar los medios de contacto y la ubicación de la inmobiliaria, para poder comunicarme fácilmente con la empresa y localizar sus oficinas físicas.

**Prioridad:**
Should Have

**Sprint:**
Sprint 2

**Estimación:**
2 SP

**Criterios de Aceptación:**

**CA-01 — Visualización de información de contacto:**
Dado que el usuario accede a la sección de contacto, cuando ingresa desde el menú principal de la plataforma, entonces el sistema muestra dirección física, teléfono, correo electrónico y ubicación geográfica de la inmobiliaria mediante un mapa interactivo.

**CA-02 — Envío de consultas:**
Dado que el usuario completa correctamente el formulario de contacto, cuando presiona el botón de envío, entonces el sistema valida los campos obligatorios y confirma visualmente el envío exitoso de la consulta.

---

## HU-09 | Información Institucional de la Empresa

**Descripción:**
Como usuario visitante o autenticado, quiero conocer información institucional sobre la inmobiliaria, para comprender la trayectoria, misión, visión y servicios ofrecidos por la empresa antes de interactuar con la plataforma.

**Prioridad:**
Should Have

**Sprint:**
Sprint 1

**Estimación:**
2 SP

**Criterios de Aceptación:**

**CA-01 — Visualización institucional:**
Dado que el usuario accede a la sección “Quiénes Somos”, cuando navega desde el menú principal, entonces el sistema muestra información institucional de la inmobiliaria incluyendo historia, misión, visión y servicios ofrecidos.

**CA-02 — Accesibilidad y visualización:**
Dado que el usuario visualiza la página institucional desde distintos dispositivos, cuando accede al contenido, entonces la interfaz responsive adapta correctamente la información garantizando legibilidad y navegación adecuada.
