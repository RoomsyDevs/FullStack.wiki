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
| 08/10     |                    |                      |
| 09/10     |                    |                      |
| 10/10     |                    |                      |
| 11/10     |                    |                      |
| 12/10     |                    |                      |
| 13/10     |                    |                      |

## Registro de Dailys – Ignacio Martín Bentivoglio
| Día       | Actividad / Avance                                                                 | Impedimento / Novedad |
|-----------|-------------------------------------------------------------------------------------|------------------------|
| 01/10     |                                                                                     |                        |
| 02/10     |                                                                                     |                        |
| 03/10     | Reunión de Sprint Planning: definición de tareas, responsables y objetivos | Ninguno |
| 04/10     | Revisión y reorganización de historias del Sprint 1. Creación de nuevas historias para el Sprint 2: US10, US11, US12, US13, US14, US15 con sus respectivas tareas | Ninguno |
| 05/10     | Revisión y modificación de historias de usuario e issues del sprint 1, agregando las issues, asignándolas y las historias de usuario para el sprint 2. Actualización de documento IEEE-380 (Historias de Usuario, Requisitos funcionales, no funcionales y futuros). Creación de rama develop y feature/back. Resolución de US-07 'Como administrador, quiero ser el único que pueda crear cuentas admin, para evitar accesos no autorizados.' (TK52, TK53, TK54). | Ninguno |
| 06/10     | Resolución de US-09 'Como usuario anfitrión, quiero poder eliminar o poner como "no disponible" mis hospedajes registrados y que estos no aparezcan más en los listados públicos, para evitar consumo innecesario de recursos.' (TK57, TK58, TK59), prueba de código backend, implementación de mejoras | Ninguno |
| 07/10     |                                                                                     |                        |
| 08/10     |                                                                                     |                        |
| 09/10     |                                                                                     |                        |
| 10/10     |                                                                                     |                        |
| 11/10     |                                                                                     |                        |
| 12/10     |                                                                                     |                        |
| 13/10     |                                                                                     |                        |


## Registro de Dailys – Griselda Leonor Aguirre
| Día       | Actividad / Avance                                                                 | Impedimento / Novedad |
|-----------|-------------------------------------------------------------------------------------|------------------------|
| 01/10     |                                                                                     |                        |
| 02/10     |                                                                                     |                        |
| 03/10     |Reunión de Sprint Planning: definición de tareas, responsables y objetivos                                                                  | No
| 04/10     |                                                                                     |                        |
| 05/10     |- Revisión y análisis del DER.
- Revisión del Diagrama de Clases.
- Identificación de entidades clave.
- Definición de relaciones entre entidades.
                                                                                   |     No                   |
| 06/10     |Desarrollo de las siguientes **User Stories**:
  - **US08:** Registro de hospedajes con ciudad y provincia.                                                                                    |                        | No
| 07/10     | Desarrollo de las siguientes *User Stories*:
    - *US10:* Eliminación física de usuarios (rol administrador).  
  - *US11:* Eliminación de cuenta propia del usuario.   
                                                                                    |    No                    |
| 08/10     |Desarrollo de las siguientes *User Stories*:
- *US12:* Inicio de sesión con control de intentos (máximo 3).  
- Implementación y prueba de las clases:
  - *Usuario* → Métodos eliminar_usuario() y eliminar_cuenta().  
  - *Auth* → Método iniciar_sesion() con validación de contraseña y bloqueo tras 3 intentos.                                                                                    |                        | NO
| 09/10     | Actualización y sincronización de la rama feature/back.  
- Reemplazo y subida de archivos actualizados dentro de la carpeta back/:
  - usuario.py
  - hospedaje.py
  - auth.py
- Commits individuales por archivo con mensajes trazables y descriptivos.                                                                                    |                        |Confusión inicial por la existencia previa de la rama `feature/back`.
| 10/10     |    Redacción de casos de uso para el actor **Turista**.
- Redacción de casos de uso para el actor **Anfitrión**.
- Redacción de casos de uso para el actor **Administrador**.
- Inclusión de relaciones `<<include>>` y `<<extend>>` entre casos de uso.
- Generación de documento **Word** con todos los casos de uso detallados.
 Generación de diagrama de casos de uso en formato **Draw.io**.
- Organización de actores y funcionalidades por módulo.                                                                                |                        | No
| 11/10     |                                                                                     |                        |
| 12/10     |                                                                                     |                        |
| 13/10     |                                                                                     |                        |


## Registro de Dailys – Integrante
| Día       | Actividad / Avance                                                                 | Impedimento / Novedad |
|-----------|-------------------------------------------------------------------------------------|------------------------|
| 01/10     |                                                                                     |                        |
| 02/10     |                                                                                     |                        |
| 03/10     |                                                                                     |                        |
| 04/10     |                                                                                     |                        |
| 05/10     |                                                                                     |                        |
| 06/10     |                                                                                     |                        |
| 07/10     |                                                                                     |                        |
| 08/10     |                                                                                     |                        |
| 09/10     |                                                                                     |                        |
| 10/10     |                                                                                     |                        |
| 11/10     |                                                                                     |                        |
| 12/10     |                                                                                     |                        |
| 13/10     |                                                                                     |                        |


## Registro de Dailys – Integrante
| Día       | Actividad / Avance                                                                 | Impedimento / Novedad |
|-----------|-------------------------------------------------------------------------------------|------------------------|
| 01/10     |                                                                                     |                        |
| 02/10     |                                                                                     |                        |
| 03/10     |                                                                                     |                        |
| 04/10     |                                                                                     |                        |
| 05/10     |                                                                                     |                        |
| 06/10     |                                                                                     |                        |
| 07/10     |                                                                                     |                        |
| 08/10     |                                                                                     |                        |
| 09/10     |                                                                                     |                        |
| 10/10     |                                                                                     |                        |
| 11/10     |                                                                                     |                        |
| 12/10     |                                                                                     |                        |
| 13/10     |                                                                                     |                        |

## Review – Demo funcional

## Retrospective – Sprint 2
**Lo que funcionó bien:**

**Lo que se puede mejorar:**

**Compromisos para el próximo sprint:**

## Novedades del equipo
