
# Análisis de requisitos

## Proyecto Noroeste Diseño S.L.

## 1. Requisitos funcionales

| ID | Descripción | Prioridad |
| --- | --- | --- |
| RF01 | El sistema deberá permitir almacenar y consultar documentos desde una ubicación compartida accesible desde los equipos de los trabajadores. | Must |
| RF02 | El sistema deberá permitir asignar una cuenta de usuario individual a cada trabajador. | Must |
| RF03 | El sistema deberá permitir gestionar los permisos de acceso, restringiendo los documentos de facturación y nóminas a administración y dirección. | Must |
| RF04 | El sistema deberá permitir retirar el acceso a los trabajadores que abandonen la empresa. | Must |
| RF05 | El sistema deberá realizar copias de seguridad automáticas todos los días. | Must |
| RF06 | El sistema deberá permitir recuperar documentos a partir de las copias de seguridad de los últimos 30 días. | Must |
| RF07 | El sistema deberá permitir el acceso remoto a los recursos autorizados de la empresa. | Must |
| RF08 | El sistema deberá generar avisos cuando se produzcan fallos importantes en los servidores o en las copias de seguridad. | Should |
| RF09 | El sistema deberá disponer de un panel desde el que consultar el estado general de los servicios. | Could |

## 2. Requisitos no funcionales

| ID | Descripción | Prioridad |
| --- | --- | --- |
| RNF01 | El sistema de almacenamiento deberá disponer de una capacidad útil inicial mínima de 4 TB. | Must |
| RNF02 | Las comunicaciones utilizadas para el acceso remoto deberán estar cifradas. | Must |
| RNF03 | El acceso a los datos deberá recuperarse en un máximo de dos horas ante un fallo del sistema de almacenamiento. | Must |
| RNF04 | El sistema deberá soportar al menos seis conexiones remotas simultáneas. | Must |
| RNF05 | La infraestructura deberá permitir incorporar nuevos trabajadores sin necesidad de sustituir toda la infraestructura existente. | Should |
| RNF06 | La solución deberá disponer de documentación sobre el funcionamiento de la infraestructura. | Must |

## 3. Justificación de prioridades

- **Requisito: RF05 - Copias de seguridad automáticas.**
- **Justificación:** Se considera Must porque el director de la empresa ha indicado que evitar la pérdida de información de sus clientes es la principal prioridad. Las copias diarias son imprescindibles para proteger los datos.

- **Requisito: RF08 - Avisos ante fallos.**
- **Justificación:** Se considera Should porque la empresa no dispone de personal informático propio y recibir avisos facilitaría la detección de problemas. Es una funcionalidad importante para el mantenimiento de la infraestructura.

- **Requisito: RF09 - Panel de monitorización.**
- **Justificación:** Se considera Could porque el cliente lo presenta como una funcionalidad deseable. Podría aplazarse si el presupuesto o el tiempo disponible no permiten incorporarlo, manteniendo el sistema de avisos.

## 4. Restricciones del proyecto

| ID | Restricción | Implicaciones |
| --- | --- | --- |
| R01 | Presupuesto máximo de 8.000 euros. | Limita la adquisición de equipamiento y otros recursos necesarios para el proyecto. |
| R02 | Plazo máximo de seis semanas. | Obliga a organizar y priorizar las tareas para cumplir la fecha de finalización. |
| R03 | Reutilización del equipamiento existente siempre que sea viable. | Será necesario evaluar el estado y la capacidad de los dispositivos actuales. |
| R04 | Conservación de la información existente. | La migración deberá realizarse evitando la pérdida de datos. |
| R05 | Minimización de las interrupciones durante la jornada laboral. | Las tareas que afecten a los servicios deberán planificarse teniendo en cuenta el horario de lunes a viernes, de 8:00 a 17:00. |
| R06 | Autorización previa de las paradas de los servicios. | Las interrupciones deberán acordarse con la dirección antes de realizarse. |
| R07 | Dedicación no exclusiva del equipo técnico. | La planificación deberá adaptarse a la disponibilidad del responsable de proyecto, el técnico de sistemas y el técnico de redes y seguridad. |

## 5. Criterios de aceptación

| Requisito | Criterio de aceptación |
| --- | --- |
| RF03 | Se comprobará que un usuario de administración y otro de dirección pueden acceder a los documentos de facturación y nóminas. Un usuario del departamento técnico deberá tener denegado el acceso. |
| RF05 | Se revisará el registro de ejecución de las copias de seguridad durante varios días consecutivos y se comprobará que se ha realizado una copia automática cada día sin intervención manual. |
| RNF03 | Se simulará un fallo del sistema de almacenamiento en un entorno controlado y se medirá el tiempo necesario para recuperar el acceso a los datos. El tiempo no deberá superar las dos horas. |

## 6. Información pendiente de confirmar

1. ¿Cuántos trabajadores espera incorporar la empresa en los próximos años?

2. ¿Cuál es el crecimiento aproximado del volumen de información almacenada cada año?

3. ¿Qué personas deberán recibir los avisos relacionados con los fallos de los servidores y las copias de seguridad?

4. ¿Qué horarios están disponibles para realizar los trabajos que requieran detener los servicios?

5. ¿Desde qué dispositivos accederán los trabajadores a los recursos de la empresa cuando realicen teletrabajo?

6. ¿Qué disponibilidad concreta tendrá cada profesional del equipo técnico durante las seis semanas del proyecto?

7. ¿Qué trabajadores deberían recibir la sesión de formación básica y qué contenidos debería incluir?
