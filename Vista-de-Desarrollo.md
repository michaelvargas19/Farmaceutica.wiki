## Diagrama de Paquetes


![](https://github.com/michaelvargas19/Farmaceutica/blob/main/Diagramas/Paquetes.png?raw=true)


## Diagrama de Componentes


![](https://github.com/michaelvargas19/Farmaceutica/blob/main/Diagramas/Componentes.jpeg?raw=true)

En la Ilustración se puede ver el diagrama de componentes del sistema E-Commerce. Este incluye los siguientes componentes:


**Portal Despachos**
* **Descripción:**
Este componente abarca los subcomponentes encargados de la presentación, estructura de datos y controladores de comunicación para presentar la información por medio de un portal web. Consume los servicios web que expone el componente Server Portal Despachos por medio del protocolo http.
* **Justificación:**
Separar la responsabilidad de la presentación del sistema y asegurar que la comunicación entre el cliente y el componente servidor sea segura.


**Server Portal Despachos**
* **Descripción:**
Este componente opera como servidor y contiene los subcomponentes encargados de atender las peticiones y actividades relacionadas a la gestión del proceso de integración de despachos con el ERP, gestionar la subasta del despacho, seleccionar la oferta y seleccionar servicio.
* **Justificación:**
Atender las peticiones de forma que centraliza la lógica de negocio para la gestión del proceso de despacho.


**ES Proveedores**
* **Descripción:**
Este componente es encargado de gestionar las peticiones B2B mediante protocolos SOAP y HTTP con los proveedores. El componente expondrá un servicio tipo Entidad el cual brindará como principales capacidades recibir la notificación de servicios y precios, y cotizaciones a los despachos publicados. 
Mediante la notificación de servicios que brinda el proveedor, adicionalmente realiza la suscripción a las categorías de despachos a los cuales espera recibir notificaciones para que posteriormente el proveedor notifique sus cotizaciones.
* **Justificación**
Desacoplar y centralizar la lógica relacionada a la recepción de información B2B con los proveedores. Adicionalmente habilitar 2 protocolos que operan como canales de recepción de mensajes de proveedores.


**US Notificaciones**
* **Descripción**
Este componente es encargado de gestionar las peticiones mediante protocolos HTTP con el servidor de despachos. El componente expondrá un servicio tipo utilidad el cual brindará como principales capacidades enviar notificaciones de publicación de despachos para cotizar en los protocolos establecidos, utilizar el API de un tercero que permita enviar correo electrónico, mensajes de texto SMS.
* **Justificación**
Desacoplar, reutilizar y centralizar el proceso de notificaciones mediante API de un tercero.

**TS Despachos**
* **Descripción**
Este componente tiene la responsabilidad de ejecutar tareas que dependen del tiempo o son de larga duración, como, por ejemplo: validación de vencimientos de los despachos, o cierre de la subasta. Reintento de mensajes que han sido encolados porque no han podido ser notificados.
* **Justificación**
Desacoplar y centralizar las tareas de larga duración relacionadas al proceso de despacho.
