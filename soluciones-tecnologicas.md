# Estudio de soluciones tecnológicas — Noroeste Diseño S.L.

## 1. Introducción

El objetivo de este estudio es seleccionar una infraestructura coherente que permita centralizar documentos, administrar usuarios y permisos, automatizar copias de seguridad, facilitar el acceso remoto seguro y supervisar los servicios informáticos.

La propuesta es provisional: se conocen los cinco ámbitos de la actividad 2, pero falta contrastarlos con el encargo profesional y el análisis de requisitos de la actividad anterior. Se plantea como hipótesis una infraestructura local basada en Linux y compatible con clientes Windows. Se prioriza el software libre, sin asumir que el cliente haya impuesto esta condición. No se conocen el presupuesto, los sistemas actuales ni el volumen de datos.

## 2. Necesidades de referencia

Estos identificadores son provisionales y no sustituyen los requisitos oficiales de la actividad anterior.

| ID | Necesidad identificada en la actividad 2 | Comprobación propuesta para una futura implantación |
| --- | --- | --- |
| N01 | Almacenamiento centralizado | Acceder a documentos compartidos desde un equipo autorizado. |
| N02 | Gestión de usuarios y permisos | Comprobar que cada usuario accede únicamente a los recursos permitidos. |
| N03 | Copias automatizadas | Ejecutar una copia programada y recuperar un archivo de prueba. |
| N04 | Acceso remoto seguro | Acceder a un recurso interno mediante una conexión VPN autorizada. |
| N05 | Monitorización | Detectar la caída simulada de un servicio y generar una alerta. |

## 3. Investigación y comparación de alternativas

### 3.1. Almacenamiento centralizado de documentos

| Criterio | Samba | Nextcloud |
| --- | --- | --- |
| Funcionalidades | Carpetas compartidas mediante SMB, permisos y acceso desde la red. | Acceso web, sincronización, compartición y colaboración mediante aplicaciones adicionales. |
| Necesidades | N01 y N02. | N01 y N02. |
| Coste y licencia | GPLv3; sin coste de licencia. | Servidor comunitario AGPLv3; soporte empresarial opcional de pago. |
| Recursos | Servidor Linux, almacenamiento dimensionado y red local. | Servidor web, PHP, base de datos y almacenamiento; recursos adicionales para aplicaciones. |
| Dificultad | Media: configuración SMB, permisos e integración con el dominio. | Media-alta: mantenimiento de la aplicación web y sus dependencias. |
| Ventajas | Integración nativa con el explorador de Windows; sencillo para carpetas de red. | Acceso mediante navegador y sincronización entre dispositivos. |
| Inconvenientes | Sin interfaz web de archivos nativa; acceso externo mediante VPN. | Mayor complejidad y mantenimiento de componentes web. |
| Compatibilidad | Windows mediante SMB, Linux y macOS; comprobar versiones y permisos. | Navegadores y clientes Windows, Linux y macOS; integración LDAP/AD posible. |

**Selección: Samba.** Para el acceso a carpetas de red resulta una opción directa y se integra con Samba AD DC. Si el cliente exige colaboración web o sincronización, habría que reconsiderar Nextcloud.

Referencias oficiales: [Samba](https://www.samba.org/) · [Nextcloud](https://nextcloud.com/) · [Documentación de Nextcloud](https://docs.nextcloud.com/).

### 3.2. Gestión de usuarios y permisos

| Criterio | Samba AD DC | Microsoft Active Directory Domain Services |
| --- | --- | --- |
| Funcionalidades | Dominio, cuentas, grupos, autenticación Kerberos, LDAP y DNS. | Dominio, cuentas, grupos, autenticación centralizada y directivas de grupo. |
| Necesidades | N02 y control de acceso a N01. | N02 y control de acceso a N01. |
| Coste y licencia | GPLv3; sin coste de licencia. | Software propietario; normalmente requiere licencias Windows Server y CAL de acceso, según condiciones aplicables. |
| Recursos | Servidor Linux, DNS correcto, sincronización horaria y almacenamiento. | Windows Server, DNS, sincronización horaria y recursos según edición y carga. |
| Dificultad | Media-alta: administración de dominio y servicios asociados. | Media-alta: administración de Windows Server, dominio y directivas. |
| Ventajas | Integración con Samba y reducción del coste de licencias. | Herramientas de administración Microsoft y amplia integración con su ecosistema. |
| Inconvenientes | No ofrece todas las funciones de las versiones actuales de AD de Microsoft. | Coste de licencias y dependencia del ecosistema Windows Server. |
| Compatibilidad | Clientes Windows con edición apta para unirse al dominio; Linux mediante herramientas compatibles. | Clientes Windows compatibles con dominio; Linux mediante integración adicional. |

**Selección: Samba AD DC.** Permite centralizar usuarios y grupos sin adquirir licencias de Windows Server para el dominio. Se propone separar el controlador de dominio del servidor de archivos miembro. La elección depende de comprobar las ediciones de Windows y las funciones de dominio requeridas.

Referencias oficiales: [Samba Wiki](https://wiki.samba.org/) · [Microsoft AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) · [Licencias Windows Server](https://www.microsoft.com/en-us/windows-server/pricing).

### 3.3. Copias de seguridad automatizadas

| Criterio | BorgBackup | Restic |
| --- | --- | --- |
| Funcionalidades | Copias deduplicadas, comprimidas y cifradas; repositorios locales o remotos por SSH. | Copias incrementales deduplicadas y cifradas; repositorios locales, SFTP y almacenamiento de objetos compatible. |
| Necesidades | N03. | N03. |
| Coste y licencia | BSD de 3 cláusulas; sin coste de licencia. | BSD de 2 cláusulas; sin coste de licencia. |
| Recursos | Equipo de origen, repositorio independiente, espacio y CPU para procesar copias. | Equipo de origen, repositorio independiente, espacio y memoria según datos. |
| Dificultad | Media: comandos, programación externa y política de retención. | Media: comandos, programación externa y gestión de credenciales. |
| Ventajas | Adecuado para servidores Linux y copias remotas por SSH; conserva metadatos compatibles. | Multiplataforma y variedad de destinos de almacenamiento. |
| Inconvenientes | Menos adecuado para clientes Windows nativos; requiere gestionar repositorios y claves. | Hay que verificar la conservación de metadatos y permisos necesarios según plataforma. |
| Compatibilidad | Adecuado para servidor de archivos Linux; comprobar ACL y restauración. | Compatible con Linux, Windows y macOS; comprobar metadatos en restauración. |

**Selección: BorgBackup.** Encaja con un servidor de archivos Linux. Se propone automatizar copias mediante un temporizador del sistema, utilizar un repositorio separado y realizar pruebas de recuperación. Para el dominio se generará una copia coherente mediante las herramientas de backup de Samba antes de incorporarla al repositorio. La frecuencia y retención se acordarán con el cliente; como propuesta inicial, una copia diaria. Se recomienda una estrategia 3-2-1 y una copia aislada o protegida contra borrado.

Referencias oficiales: [BorgBackup](https://borgbackup.readthedocs.io/) · [Restic](https://restic.net/) · [Documentación de Restic](https://restic.readthedocs.io/).

### 3.4. Acceso remoto seguro

| Criterio | WireGuard | OpenVPN Community |
| --- | --- | --- |
| Funcionalidades | VPN cifrada basada en claves públicas y privadas, mediante UDP. | VPN mediante TLS, con certificados y opciones de autenticación adicionales. |
| Necesidades | N04. | N04. |
| Coste y licencia | Implementaciones libres; GPLv2 en el componente del kernel Linux. | GPLv2 para la edición comunitaria; productos comerciales aparte. |
| Recursos | Pasarela VPN, conectividad, reglas de cortafuegos y clientes. | Pasarela VPN, conectividad, certificados, cortafuegos y clientes. |
| Dificultad | Media: claves por dispositivo, rutas y revocación manual o automatizada. | Media-alta: certificados, configuración TLS y gestión de clientes. |
| Ventajas | Configuración compacta y buen rendimiento. | Flexibilidad de autenticación y transporte UDP o TCP. |
| Inconvenientes | No integra por sí solo autenticación de usuarios del dominio ni MFA. | Mayor complejidad de configuración y mantenimiento de certificados. |
| Compatibilidad | Clientes Windows, Linux, macOS y móviles; requiere conectividad UDP. | Clientes Windows, Linux, macOS y móviles; útil en redes con restricciones de transporte. |

**Selección: WireGuard.** Permite conectar dispositivos autorizados a la red interna sin publicar SMB en Internet. Se asignarán claves individuales, se limitará el tráfico mediante cortafuegos y se retirarán claves cuando corresponda. El acceso a documentos seguirá requiriendo credenciales y permisos del dominio. Si el cliente exige MFA o autenticación VPN ligada al directorio, habrá que revisar la selección.

Referencias oficiales: [WireGuard](https://www.wireguard.com/) · [OpenVPN Community](https://openvpn.net/community/).

### 3.5. Monitorización de sistemas y servicios

| Criterio | Zabbix | Nagios Core |
| --- | --- | --- |
| Funcionalidades | Métricas, gráficos, alertas, agentes, SNMP y comprobaciones de servicios. | Comprobaciones de equipos y servicios mediante plugins, estados y alertas. |
| Necesidades | N05 y seguimiento de N03 mediante comprobaciones adicionales. | N05 y seguimiento de N03 mediante plugins. |
| Coste y licencia | AGPLv3 desde la versión 7.0; versiones anteriores GPLv2. Soporte comercial opcional. | GPLv2; edición Core sin coste de licencia. Nagios XI es un producto distinto. |
| Recursos | Servidor, base de datos, interfaz web y agentes o comprobaciones remotas. | Servidor Linux, interfaz web y plugins; agentes según los equipos. |
| Dificultad | Media-alta: instalación de componentes y configuración de plantillas y alertas. | Media-alta: configuración de objetos, plugins y notificaciones. |
| Ventajas | Históricos, paneles y plantillas integrados. | Flexible y ampliable mediante plugins. |
| Inconvenientes | Consumo de almacenamiento por históricos y mantenimiento de base de datos. | Gráficos históricos y ciertas funciones requieren componentes adicionales. |
| Compatibilidad | Agentes Linux y Windows, SNMP y comprobaciones de red. | Linux y Windows mediante agentes o plugins compatibles; comprobaciones de red. |

**Selección: Zabbix.** Facilita la supervisión centralizada de espacio en disco, disponibilidad de servidores y servicios. Se añadirán comprobaciones del resultado y antigüedad de las copias de seguridad, así como del estado de la VPN. Las alertas deberán probarse antes de dar por válida la futura implantación.

Referencias oficiales: [Zabbix](https://www.zabbix.com/) · [Documentación de Zabbix](https://www.zabbix.com/documentation/current/en/manual) · [Nagios Core](https://www.nagios.org/projects/nagios-core/).

## 4. Propuesta tecnológica global

| Tecnología seleccionada | Finalidad | Necesidades de referencia |
| --- | --- | --- |
| Samba | Compartir documentos mediante carpetas de red. | N01, N02 |
| Samba AD DC | Centralizar cuentas, grupos y autenticación. | N02 |
| BorgBackup | Automatizar copias y permitir restauraciones. | N03 |
| WireGuard | Proporcionar acceso remoto cifrado. | N04 |
| Zabbix | Supervisar infraestructura y generar alertas. | N05, seguimiento de N03 |

## 5. Integración de las soluciones

Se propone una infraestructura Linux con servicios separados lógica o físicamente según los recursos disponibles. Samba AD DC gestionará el dominio y el servidor de archivos Samba se unirá a él como miembro. Los permisos de las carpetas se asignarán mediante grupos del dominio.

Los trabajadores autorizados podrán acceder desde la red local o mediante WireGuard, con las rutas y reglas necesarias para llegar a los servicios internos y resolver el DNS del dominio. No se expondrán directamente los servicios SMB ni el controlador de dominio a Internet.

BorgBackup protegerá los documentos y las copias coherentes de la configuración del dominio en un repositorio independiente. Zabbix supervisará los servidores, los servicios y los resultados de las copias mediante agentes, plantillas o comprobaciones específicas. La monitorización no sustituye las pruebas de restauración.

La propuesta reduce el coste de licencias, pero no elimina los gastos de equipos, almacenamiento, conectividad, soporte y administración. Antes de aprobarla habrá que comprobar el inventario existente, las versiones de los clientes, el volumen de datos, el presupuesto, la conectividad, los plazos y las exigencias de seguridad y recuperación. Los recursos descritos son orientativos, no un dimensionamiento definitivo.

## 6. Conclusión

Las cinco soluciones pueden integrarse en una infraestructura común y cubren los ámbitos indicados en la actividad. La selección es provisional hasta contrastarla con los requisitos y restricciones reales de Noroeste Diseño S.L. No se ha realizado ninguna instalación ni configuración: este documento servirá como base para planificar las tareas posteriores.

Los enlaces anteriores son referencias oficiales recomendadas para verificar las características y licencias; no se ha realizado una comprobación en línea de sus versiones o precios actuales.
