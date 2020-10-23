## OverView

El sistema de Ofertas de la farmacéutica está dividido en capas basado en el patrón de arquitectura estructural Layers. El patrón nuclear de la solución es Cliente-Servidor.

![](https://github.com/michaelvargas19/Farmaceutica/blob/main/Diagramas/OverView.png?raw=true)

En la Ilustración 2 se muestran las capas de distribución del sistema de ofertas de la Farmacéutica Javeriana, definidas de la siguiente manera:
* ** Portal de Ofertas: **
En esta capa está presente la lógica de presentación del sistema. Adicionalmente se alojan los Servicios Web expuestos para la integración de los sistemas de los proveedores. Se encuentra en la red pública o no militarizada.
* **Integración de Ofertas: **
Ofrece interfaces públicas de conexión para las transacciones comerciales entre empresas (B2B). Se encuentra en la red no militarizada.
* **Servidor de Ofertas: **
En esta capa se contempla la lógica, el modelo, los servicios de negocio, e integración con mensajería y el ERP. Se encuentra en la red privada o militarizada.
* **EIS (Enterprise Information System): **
En esta capa se encuentran las bases de datos de Ofertas y el ERP.


## 

