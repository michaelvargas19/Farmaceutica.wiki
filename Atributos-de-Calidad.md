A continuación, se muestra la descripción de los requisitos no funcionales, usando la técnica Escenario de calidad del SEI.

### Escenario de Reusabilidad

**“El proveedor puede acceder al sistema mediante el portal web o la interfaz de integración y disponer de las mismas funciones”**
* **Fuente:**
Usuario
* **Estímulos:**
Ejecutar funciones del sistema
* **Artefacto:**
Portal web e interfaz definida
* **Entorno:**
Operación Normal
* **Respuesta:**
Se implementan componentes con responsabilidades definidas para ser usados por oros módulos del sistema
* **Medición de Respuesta:**
Componentes implementados con responsabilidades definidas
	
### Escenario de Interoperabilidad

**“Los sistemas de los proveedores pueden integrarse mediante una interfaz definida, para consultar los despachos ofertados y aplicar los mismos”**
* **Fuente:**
Proveedor
* **Estímulos:**
Consultar despachos ofertados y hacer ofertas
* **Artefacto:**
Sistema del proveedor
* **Entorno:**
Operación Normal
* **Respuesta:**
Interfaz definida para el consumo de estas funciones
* **Medición de Respuesta:**
Se debe consumir desde diversos Software y Hardware

### Escenario de Desempeño

**“El sistema debe soportar los picos de visitas y solicitudes, que se esperan en los últimos días de cada mes, correspondientes al 40% del total de los usuarios”**
* **Fuente:**
Usuario
* **Estímulos:**
Llegan los últimos días del mes y las solicitudes incrementan un 40% del total de los usuarios
* **Artefacto:**
Portal web e interfaz definida
* **Entorno:**
Operación sobrecarga
* **Respuesta:**
Se incrementa el procesamiento del servidor de aplicaciones y base de datos
* **Medición de Respuesta:**
El sistema responde al usuario en máximo 5 segundos y atiende todas las peticiones

### Escenario de Confidencialidad

**“El sistema debe autenticar y autorizar el acceso de los usuarios al sistema por el portal web y por la interfaz de integración”**
* **Fuente:**
Usuario no autorizado
* **Estímulos:**
Intentar acceder a la información
* **Artefacto:**
Portal web e interfaz definida
* **Entorno:**
Operación Normal
* **Respuesta:**
Se rechaza el acceso al sistema
* **Medición de Respuesta:**
El sistema debe rechazar el 100% de las solicitudes de acceso no autenticadas ni autorizadas.

### Escenario de Integridad

**“Cuando una oferta de despacho se cierre, el sistema debe rechazar las ofertas que se le hagan al mismo”**
* **Fuente:**
Cliente
* **Estímulos:**
Cierre de oferta de despacho
* **Artefacto:**
Ofertas de servicio hechas a los despachos
* **Entorno:**
Operación Normal
* **Respuesta:**
 Cuando se cierra una oferta de despacho se debe desactivar la opción para aplicar ofertas al mismo
* **Medición de Respuesta:**
Cuando se cierra una oferta de despacho no se recibe ninguna oferta de servicio

### Escenario de Autenticidad

**“El sistema debe solicitar las credenciales de acceso, usuario y contraseña, para acceder al sistema por medio del portal web”**
* **Fuente:**
Usuario
* **Estímulos:**
Iniciar Sesión
* **Artefacto:**
Portal Web
* **Entorno:**
Operación Normal
* **Respuesta:**
Autorización de ingreso o ventana de error de credenciales
* **Medición de Respuesta:**
Iniciar la sesión del 100% de los usuarios que ingresen bien sus credenciales

**“El sistema debe autorizar el consumo de los servicios web que se hagan por medio de la interfaz definida para la integración con sistemas externos”**
* **Fuente:**
Aplicaciones de proveedores
* **Estímulos:**
Consumir servicios
* **Artefacto:**
Interfaz de integración
* **Entorno:**
Operación Normal
* **Respuesta:**
Procesamiento de la solicitud o rechazo cuando no se cumplan las condiciones
* **Medición de Respuesta:**
Iniciar la sesión del 100% de los usuarios que ingresen bien sus credenciales

### Escenario de Disponibilidad

**“El sistema debe asegurar una disponibilidad del 99.99% en horas de oficina (de 7:00 am a 7 pm)”**
* **Fuente:**
Interacción de los usuarios
* **Estímulos:**
El usuario interactúa con la página dentro del rango de tiempo establecido
* **Artefacto:**
Sistema de oferta de despachos
* **Entorno:**
Operación Normal
* **Respuesta:**
Visualización e interacción con el sitio web
* **Medición de Respuesta:**
Acceso a las plataformas en el horario establecido y respuesta a peticiones en máximo 5 segundos

### Escenario de Usabilidad

**“El usuario debe poder consular graficas estadísticas que representen el estado actual de las ofertas hechas a sus despachos publicados”**
* **Fuente:**
Usuario
* **Estímulos:**
Visualizar resumen de las subastas
* **Artefacto:**
Interfaz Gráfica
* **Entorno:**
 Operación Normal
* **Respuesta:**
Mostrar gráficos estadísticos de las ofertas a los despachos
* **Medición de Respuesta:**
Visualizar el resumen de las ofertas en solo tres (3) clics
