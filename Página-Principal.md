Con el objetivo de mostrar la aplicación de patrones de software, en este documento se hará uso de diferentes diagramas para enseñar la complejidad de los diferentes aspectos que encierra la arquitectura de la solución propuesta, para el ejercicio del Proyecto de Ofertas Farmacéutica La Javeriana.

##  Contexto del Sistema
![](https://github.com/michaelvargas19/Farmaceutica/blob/main/Diagramas/Contexto.jpg?raw=true)


## Requisitos funcionales

A continuación, se observan los requisitos funcionales mencionados en el enunciado de manera resumida.

1. Inscripción y autenticación de clientes y proveedores
2. Comunicación entre el ERP de la compañía y la plataforma de gestión de despacho a construir
3. Los sistemas de cotización de los proveedores deben integrarse con la plataforma de gestión de despacho a construir
4. El sistema debe contar con un módulo de registro de servicios que ofrecen los proveedores.
5. El sistema debe permitir que los proveedores oferten sus precios para un despacho registrado.
6. El cliente debe ser notificado de las ofertas por medio de un email y SMS.


## Fuerzas a Balancear

* **Reutilizar componentes y funcionalidades del sistema:**
Las funciones como iniciar sesión, hacer oferta y enviar notificaciones son usadas por usuarios desde distintos sistemas sin cambios en las condiciones del proceso.

* **Interoperabilidad entre distintos Hardware y Software:**
Los sistemas de los proveedores deben integrarse al sistema con cambios menores en sus arquitecturas.

* **Incremento de transacciones en los picos de trabajo:**
Durante el año existen días donde la cantidad de usuarios y peticiones que atiende el sistema aumenta de manera considerable. 

* **Acceso y Autorización de usuarios en el sistema y en las funciones:**
Se debe controlar el acceso al sistema tanto por la integración manual (presentación), como la integración del sistema

* **Disponibilidad del 99.999% durante el año:**
El proceso de despacho es indispensable para la operación de la Farmacéutica y por ende el sistema será considerado un sistema Core de la empresa

* **Resumen de la actividad de las ofertas en los despachos:**
El usuario propietario de los despachos podrá ver estadísticas acerca del estado de las aplicaciones hechas por todos los proveedores.


## Conseciencias

### Restricciones

* El uso de una arquitectura en capas implica realizar cambios en cascada sobre los componentes involucrados.
* Poca eficiencia ya que la ejecución de una función del sistema consume más de un recurso 
* La granularidad de los componentes lógicos es guiada por la arquitectura orientada a servicios definiendo componentes bajo el principio SOLID


### Beneficios

* Transparencia en la ubicación de los componentes clientes del sistema
* Reutilizar componentes lógicos implementados
* Incrementar la diversificación de proveedores



## Vista Lógica


## Vista de Procesos

## Vista de Desarrollo

## Vista Física


