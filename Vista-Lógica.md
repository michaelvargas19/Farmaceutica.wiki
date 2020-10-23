## OverView


El sistema de Ofertas de la farmacéutica está dividido en capas basado en el patrón de arquitectura estructural Layers. El patrón nuclear de la solución es Cliente-Servidor.


![](https://github.com/michaelvargas19/Farmaceutica/blob/main/Diagramas/OverView.png?raw=true)


En la Ilustración 2 se muestran las capas de distribución del sistema de ofertas de la Farmacéutica Javeriana, definidas de la siguiente manera:
* Portal de Ofertas: 
En esta capa está presente la lógica de presentación del sistema. Adicionalmente se alojan los Servicios Web expuestos para la integración de los sistemas de los proveedores. Se encuentra en la red pública o no militarizada.
* Integración de Ofertas:
Ofrece interfaces públicas de conexión para las transacciones comerciales entre empresas (B2B). Se encuentra en la red no militarizada.
* Servidor de Ofertas:
En esta capa se contempla la lógica, el modelo, los servicios de negocio, e integración con mensajería y el ERP. Se encuentra en la red privada o militarizada.
* EIS (Enterprise Information System):
En esta capa se encuentran las bases de datos de Ofertas y el ERP.


## Diagrama de Clases


En la Ilustración 3 Diagrama de clases podemos observar los distintos conectores y componentes lógicos con sus respectivos atributos y operaciones para la arquitectura lógica propuesta. A continuación, se describen los componentes:


![](https://github.com/michaelvargas19/Farmaceutica/blob/main/Diagramas/Clases.png?raw=true)


* Portal Web: Esta será la capa de presentación para el sistema de ofertas, a través de este, previo registro y autenticación de los usuarios, se accederá a los recursos de oferta y despacho tales como reportes de proveedores, histórico de notificaciones o reportes de despachos.
* Portal de proveedor: Este componente lógico representa al sistema de los proveedores que lo tienen, a través de este recibirán los eventos de un nuevo despacho y desde el mismo también podrán enviar ofertas de servicio. 
* ERP: Esta es nuestro sistema actual para la gestión de recursos de la compañía y con el cual nos comunicaremos recibiendo los despachos que desde allí se carguen.
* Despacho: Este componente representa la unidad a partir de la cual se generarán múltiples eventos, uno el de notificación a proveedores cuando se carga un nuevo despacho, un segundo el de asociar las ofertas validas cuando la fecha de cierre del despacho se efectúe y finalmente el de notificación de las ofertas validas al cliente con la recomendación basada en precio. 
* Oferta: De acuerdo con el diagrama un despacho puede tener cero o muchas ofertas, las ofertas se podrán aplicar con un precio a indicar a forma de subasta por el proveedor cuando el proceso se haga manualmente.
* Usuario: Esta unidad representa a los usuarios del sistema y como operaciones importantes para la seguridad de la plataforma se encuentran la autenticación y registro de los mismos entre otros.
* Proveedor: este usuario que hereda de la clase antes presentada tiene como atributo diferencial el nombre de la empresa a la que pertenece.
* Cliente: Este es el usuario que sería eventualmente el administrador de la plataforma de gestión de despacho.
* OfertaValida: la información que abarcara este componente se desprende del proceso automático necesario al cierre de la fecha de despacho.
* Catalogo: Corresponde a la unidad que podrá ser consultada a través del portal en donde se cargaran los servicios ofrecidos por los distintos proveedores.
* Servicio: Para que se pueda hacer la vinculación de oferta con los servicios cargados, estos deben tener principalmente el tonelaje a transportar, el destino, origen y el precio.
* Reportes: Este es un componente de consulta que el Cliente utilizará para el seguimiento y administración del proceso de gestión de despacho  

