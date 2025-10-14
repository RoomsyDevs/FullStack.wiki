# Evidencia de Aprendizaje 3 – Sprint 2

**Apertura:** miércoles 1 de octubre de 2025, 00:00  
**Cierre:** lunes 13 de octubre de 2025, 23:59  
**Objetivo:** Construcción final del proyecto web

---

## Sprint Planning

**Día:** viernes 3/10  
**Horario:** 17:00 a 18:00  
**Duración:** 1 hora  
**Formato:** virtual por Meet  
**Participantes:** Agustina Alonzo, Florencia Lorenzati, Griselda Aguirre, Ignacio Bentivoglio, Sofia Martinez.

**Objetivos:**
- Definir tareas del Sprint 2
- Revisar historias anteriores y corregirlas.
- Asignar responsables.
- Actualizar documentación técnica y funcional
- Organizar tareas en GitHub con milestone y vinculación a historias

---

### Revisión de documentación
- En la reunión de planning se planteó modificar las historias de usuario en base a lo propuesto por los docentes y al feedback recibido. Se comenzó a dividir las tareas específicas por historia con criterio, para mejorar la planificación y la vinculación con GitHub. Además, se deben renombrar las issues anteriores para que correspondan con las historias, tareas y milestones. 
- Documento IEEE 830, README y Wiki se verificará que refleje correctamente los avances del equipo.

---

### Backlog del Sprint 2

Las tareas están organizadas por área y vinculadas a historias de usuario en proceso de revisión.

### Frontend – Agustina y Florencia
- Corregir el navbar de galería  
- Ubicar index.html en la raíz del sitio  
- Homogeneizar pie de página  
- Corrección del botón “Ver más hospedajes” en home (no redirige a galería)  
- Descripción de mínimo 4 servicios
- Aplicar Web Semántica en toda la web  
- Diseño visual del formulario de registro y login (Figma)
- Formulario de login con validaciones HTML, JS y mensajes personalizados
- Formulario de registro con validaciones HTML, JS y mensajes personalizados
- Formulario de contacto (SMTP)
- Diseño y maquetado de la vista individual del hospedaje (maquetado, carrusel) + contacto con anfitrión (validaciones)

### Backend – Griselda e Ignacio
- Modelo de caso de uso por módulo
- Restricción en creación de usuarios "admin" (Para que solo otro usuario admin pueda crear a otro usuario admin - Ya rol "admin" no disponible en registro de cuenta)
- Registro de hospedajes con ubicación (Agregar inputs para ciudad y provincia, crear función *"validar_ubicacion"*)
- Crear función *"hospedaje_disponible()"* (Para cambiar estado de hospedaje a "disponible/no disponible")
- Cambiar lógica de eliminación (Ya no usaremos más eliminación "lógica", ahora se implementa "eliminación física" - *hospedajes propios, cuenta propia, eliminación de cuenta no admin* (Solo un admin puede eliminar otras cuentas, que no sean admin)
- Seguridad en inicio de sesión (Ahora habrá contador de intentos fallidos al poner la contraseña, *solo 3 intentos*)
- Se refactoriza el código para que cumpla con los estándares de `Modularización Orientada a Objetos`.
- Gestión de hospedajes, ahora se permite visualización de ubicaciones (provincia y ciudad) a la hora de mostrar los hospedajes

---

### Mantenimiento pre-Sprint
- 30/09 – Eliminación de ramas innecesarias en GitHub: Griselda Aguirre, Ignacio Bentivoglio, Florencia Lorenzati

## Registro de Dailys - María Florencia Lorenzati 
| Día       | Actividad | Impedimento/novedad |
|-----------|--------------------|----------------------|
| 01/10     |                    |                      |
| 02/10     |                    |                      |
| 03/10     | Reunión de Sprint Planning: definición de tareas, responsables y objetivos | No |
| 04/10     | Revisión y reorganización de historias del Sprint 1. Creación de nuevas historias para el Sprint 2. | No |
| 05/10     | Se ajustaron nuevamente historias de usuario personales. Se ajustaron y renombraron issues de Sprint 1. Se agregaron y asignaron nuevas issues para Sprint 2. Se modificó documento IEEE830 (Historias de Usuario, Requisitos funcionales, no funcionales y futuros. Se añadó sprintbacklog) | No |
| 06/10     | Creación de rama feature/front. Issues: TK-75, TK-35-FIX, TK-36-FIX. Homogeneización del pie de página en todas las vistas, actualización de banners hero en galería y publicar hospedaje, unificación de estilos de botones/tipografías + limpieza de clases y variables no utilizadas. Traslado del index.html a la carpeta raíz del frontend. Se realizaron pruebas de despliegue en Netlify desde la rama feature/front, con el objetivo de verificar que el sitio estático se publique correctamente y habilitar el testeo para el equipo, como paso previo a la futura comprobación y despliegue desde la rama main. | Deploy funciona correctamente. No se registró impedimentos |
| 07/10     | #TK-46 Diseño visual del formulario de login | No |
| 08/10     | Avances en la vista individual de hospedajes: estructura base | No |
| 09/10     | Continuación de la vista individual | No |
| 10/10     | Finalización de la vista individual de hospedajes. Implementación de inicio de sesión con validaciones y redirección a home. Integración de Formsubmit en formulario de publicación de hospedajes. Feedback y correcciones sobre los casos de uso realizados por mi compañera Griselda | En diseño se había pensado en un modal para el inicio y registro, se resolvió de otra manera |
| 11/10     | Ajustes en el formulario del anfitrión para comprobaciones. Merge de `feature/front` a `develop` completado (revisado y aprobado por Ignacio). Revisión y aprobación del merge de `feature/back` a `develop`, realizado por Ignacio | Problemas con Formsubmit al incorporar campo de teléfono |
| 12/10     | Revisión y aprobación del merge de feature/docs a develop, realizado por Gri. Edición de readme. Merge de `develop` a `main` completado (revisado y aprobado por Griselda). Deploy del proyecto RoomsyDevs en Netlify de carpeta front desde rama main | No |
| 13/10     | Testing con Lighthouse del sitio. Video Review | No |

## Registro de Dailys – Ignacio Martín Bentivoglio
| Día       | Actividad / Avance                                                                 | Impedimento / Novedad |
|-----------|-------------------------------------------------------------------------------------|------------------------|
| 01/10     |                                                                                     |                        |
| 02/10     |                                                                                     |                        |
| 03/10     | Reunión de Sprint Planning: definición de tareas, responsables y objetivos | Ninguno |
| 04/10     | Revisión y reorganización de historias del Sprint 1. Creación de nuevas historias para el Sprint 2: US10, US11, US12, US13, US14, US15 con sus respectivas tareas | Ninguno |
| 05/10     | Revisión y modificación de historias de usuario e issues del sprint 1, agregando las issues, asignándolas y las historias de usuario para el sprint 2. Actualización de documento IEEE-380 (Historias de Usuario, Requisitos funcionales, no funcionales y futuros). Creación de rama develop y feature/back. Resolución de #US-07 'Como administrador, quiero ser el único que pueda crear cuentas admin, para evitar accesos no autorizados.' (TK52, TK53, TK54). | Ninguno |
| 06/10     | Resolución de #US-09 'Como usuario anfitrión, quiero poder eliminar o poner como "no disponible" mis hospedajes registrados y que estos no aparezcan más en los listados públicos, para evitar consumo innecesario de recursos.' (TK57, TK58, TK59), prueba de código backend, implementación de mejoras | Ninguno |
| 07/10     |                                                                                     |                        |
| 08/10     |                                                                                     |                        |
| 09/10     | Se agrega historia de usuario y creación de issues #US-15 (TK76, TK77, TK78). Comienzo de modularización orientada a objetos. | Ninguno |
| 10/10     | Finalización, de modularización, se cierran tareas #US-15 (TK76, TK77, TK78). |                        |
| 11/10     | Se agrega historia de usuario y creación de issues #US-16 (TK80, TK81). Se finaliza tarea y cierre de issues #US-16 (TK80, TK81), aportando nuevas funcionalidades de visualización ubicación a la hora de mostrar los hospedajes (Método de clase que une dos tablas `Hospedajes` y `Ubicaciones`). Merge de `feature/back` a `develop` completado (revisado y aprobado por Florencia). Revisión y aprobación del merge de `feature/front` a `develop`, realizado por Florencia. | Ninguno |
| 12/10     | Revisión y aprobación del merge de `feature/back` a `develop`, realizado por Griselda. | Ninguno |
| 13/10     | Testing con Lighthouse del sitio. Video Review | Ninguno |


                                                                                  


## Registro de Dailys – Griselda Leonor Aguirre
| Día       | Actividad / Avance                                                                 | Impedimento / Novedad |
|-----------|-------------------------------------------------------------------------------------|------------------------|
| 01/10     |                                                                                     |                        |
| 02/10     |                                                                                     |                        |
| 03/10     | Reunión de Sprint Planning: definición de tareas, responsables y objetivos                                                                                     |     Ninguna                   |
| 04/10     |                                                                                     |                        |
| 05/10     | US01 - TK 10, TK 11. Revisión  y anáisis del DER, Diagrama de clases e identificación de entidades claves.                                                                                    | No                       |
| 06/10     |Desarrollo de US08: registro de hospedajes con ciudad y provincia.                                                                                     |       No                 |
| 07/10     | Desarrollo de US 10 Y US11 (Elimiación física de usuario(rol administrador y eliminación de cuenta propia del usuario)                                                                                    |      No                  |
| 08/10     | Desarrollo de US12 (Inicio de sesión con control de intentos (máximo 3).                                                                                    |         No               |
| 09/10     |Actualización de la rama feature/back. Remplazo y subida de archivos actualizados. Commits individuales por archivos con mensajes descriptivos.                                                                                     |No                       |
| 10/10     |Redacción de casos de usos para el actor turista, anfitrión y administrador. Inclusión de relaciones <<include>> y <<extend>> entre casos de uso. Generación de documento con casos de uso. Generación de diagrama de casos de uso en formato Draw.io                                                                                      |   No                     |
| 11/10     | Creación de la rama feature/docs para subir los diagramas y documentos actualizados del proyecto, DER,Diagrama de Clases. Se agrega los nuevos diagramas de casos de uso y documento con ejemplo de casos de uso. Continúo con revisión y actualización de la base de datos según los cambios del código realizado por mi compañero. Trabajando en la inserción de datos a la base de datos.                                                                                      |             No           |
| 12/10     | TK 12 Actualización del script.sql de la base de datos RoomsyDevs. Creación del script de inserción e implementación del CRUD para la Base de Datos. Validar que la tabla usuarios y sus campos estén correctamente definidos. Ajustar el script para contemplar roles diferenciados (admin, anfitrión, turista) |  No                      |
| 13/10     |                                                                                     |                        |


## Registro de Dailys – Sofia Desiree Martinez
| Día       | Actividad / Avance                                                                 | Impedimento / Novedad |
|-----------|-------------------------------------------------------------------------------------|------------------------|
| 01/10     |                                                                                     |                        |
| 02/10     |                                                                                     |                        |
| 03/10     |Reunion de Sprint Planning:definicion de tareas, responsables y objetivos                                                                                   |                        |
| 04/10     | -                                                                                    |                        |
| 05/10     | Editar perfil Github: foto y perfil profecional mas habilidades                                                                                      |                        |
| 06/10     |                                                                                     |                        |
| 07/10     | Revicion y repaso de IEEE-830 actualizada y product backlog                                                                                     |                        |
| 08/10     |Revicion y modificacion product backlog y IEEE-830(US12, US13, US14)                                                                                    |                        |
| 09/10     |Agregacion y modificacion coherente product backlog y IEEE-830(US12, US13, US14)                                                                                     |                        |
| 10/10     |Actualizar parte readme (Funcionalidades Clave Adicionalesen) base al IEE-830 y documentacion de actividades en la wiki                                                                                  |                        |
| 11/10     |Subir pdf IEEE-830 en la rama feature/docs  y eliminar pdf IEEE-830 antiguo                                                                                     |                        |
| 12/10     |                                                                                     |                        |
| 13/10     |                                                                                     |                        |


## Registro de Dailys – Agustina Alonzo
| Día       | Actividad / Avance                                                                 | Impedimento / Novedad |
|-----------|-------------------------------------------------------------------------------------|------------------------|
| 01/10     |                                                                                     |                        |
| 02/10     |                                                                                     |                        |
| 03/10     |  Reunión de Sprint Planning: definición de tareas, responsables y objetivos                                                                                
| 04/10     |                                                                                     |                        |
| 05/10     |  Se agregaron nuevas issues para el sprint 2                                        |                        |
| 06/10     |  Diseño en Figma pagina registro                                                                                   |                        |
| 07/10     |                                                                                     |                        |
| 08/10     |  Se agregaron datos a paginas individuales de hospedajes                                                                                 |                        |
| 09/10     |  Se arreglo redireccion de botones de Home a paginas individuales                                                                                   |                        |
| 10/10     |  Se creo pagina Registrarse con sus validaciones correspondientes. Se cerraron issues                                                                                   |                        |
| 11/10     |                                                                                     |                        |
| 12/10     |                                                                                     |                        |
| 13/10     |  Validador W3 HTML y CSS                                                                                   |                        |



## Sprint Review – Demo funcional: [roomsydevs.netlify.app](https://roomsydevs.netlify.app/)

### Enlace al Video Review: [Video](https://www.canva.com/design/DAG1sW9nets/YOVgK-of9G-KoIiSmPywiw/watch?utm_content=DAG1sW9nets&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h73bd98fa1e)

## Retrospective – Sprint 2

Durante este sprint, el equipo mantuvo una actitud colaborativa y una gran disposición para ayudarse mutuamente. Se cumplieron los objetivos dentro del tiempo estimado y se logró avanzar con las funcionalidades clave del MVP. El uso de Git y GitHub fue correcto, con commits organizados, ramas bien gestionadas y merges revisados por pares. Los roles estuvieron claros y cada integrante asumió sus responsabilidades.
Se completaron tareas importantes como el diseño visual y maquetado de las vistas principales (login, registro, hospedaje individual), validaciones en formularios, control de intentos de inicio de sesión, eliminación física de cuentas y visualización de ubicación en hospedajes. También se actualizaron todos los documentos técnicos: IEEE 830, README, Wiki, DER, diagrama de clases y casos de uso.
Los conflictos técnicos se resolvieron y comunicarnos ayudó a mantener el seguimiento del proyecto. El deploy en Netlify funcionó correctamente y permitió testear el sitio en equipo.

**Aprendizajes**

- Modularizar desde el inicio facilita la integración de nuevas funciones.
- Tener bien organizadas las historias y issues mejora la planificación.
- Las validaciones claras mejoran la experiencia del usuario.
- La documentación técnica requiere más tiempo del que parece.

**Para mejorar**

- Planificar mejor la división de  tareas para equilibrar la carga de trabajo entre los integrantes.
- Reunión con más frecuencia para mantener un mejor seguimiento del proyecto.

**Compromisos para el próximo sprint**

- Mantener y reforzar la actitud colaborativa.
- Seguir cumpliendo con los objetivos y plazos establecidos.
- Promover buenas prácticas en Git y GitHub.
- Consolidar el testing y la validación cruzada entre áreas.
