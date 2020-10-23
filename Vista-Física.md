## Diagrama de Despliegue

![](https://github.com/michaelvargas19/Farmaceutica/blob/main/Diagramas/Despliegue.png?raw=true)


**Enrutamiento**
* **Descripción:**
Elemento para configurar reglas de enrutamiento hacia el balanceador de carga externo.
* **Atributos de Calidad:**
Disponibilidad, Desempeño
* **Justificación:**
Redireccionar el tráfico desde el controlador de dominio al balanceador de carga.


**Balanceador externo**
* **Descripción:**
Balanceo de carga entre las zonas de disponibilidad de los componentes desplegados en las redes públicas.
* **Atributos de Calidad:**
Disponibilidad, Desempeño
* **Justificación**
Balancear la carga en los nodos desplegados en zonas de disponibilidad diferentes.


**Servidor aplicaciones Público**
* **Descripción:**
Nodo que contiene el servidor de aplicaciones TOMCAT y web Apache, donde se encuentra desplegados servicios que son accedidos y/o requieren de internet, y la presentación de la plataforma.
* **Atributos de Calidad:**
Disponibilidad, Desempeño, Interoperabilidad, Confidencialidad, Reusabilidad, Autenticidad, Usabilidad
* **Justificación:**
Desplegar servicios web y presentación del sistema 


**Servidor aplicaciones Público alterno**
* **Descripción:**
Nodo alterno para que haya despliegue redundante de los servicios desplegados en el TOMCAT y la presentación desplegada en Apache.
* **Atributos de Calidad:**
Disponibilidad, Desempeño, Interoperabilidad, Confidencialidad, Reusabilidad, Autenticidad, Usabilidad
* **Justificación:**
Nodo para escalar basados en las reglas del balanceador.


**Balanceador interno**
* **Descripción:**
Balanceo de carga entre las zonas de disponibilidad de los componentes desplegados en las redes internas.
* **Atributos de Calidad:**
Disponibilidad, Desempeño
* **Justificación:**
Balancear la carga en los nodos desplegados en zonas de disponibilidad diferentes.


**Servidor aplicaciones Privado**
* **Descripción:**
Nodo para alojar el servidor de aplicaciones Internet Information Services (IIS) que despliega los servicios que se ejecutan en la red privada
* **Atributos de Calidad:**
Disponibilidad, Desempeño, Interoperabilidad, Confidencialidad, Reusabilidad, Autenticidad
* **Justificación:**


**Servidor aplicaciones Privado alterno**
* **Descripción:**
Nodo alterno para alojar servidor de aplicaciones Internet Information Services (IIS) y desplegar servicios de manera redundante.
* **Atributos de Calidad:**
Disponibilidad, Desempeño, Interoperabilidad, Confidencialidad, Reusabilidad, Autenticidad
* **Justificación:**
Nodo para escalar los servicios internos basados en las reglas del balanceador.


**Servidor base de datos (Maestro)**
* **Descripción:**
Este nodo contiene la instalación de base de datos Mysql para la persistencia de datos 
* **Atributos de Calidad:**
Disponibilidad, Desempeño, Interoperabilidad, Confidencialidad, Reusabilidad
* **Justificación:**
Nodo maestro para persistencia de la solución


**Servidor base de datos (Esclavo)**
* **Descripción:**
Nodo para garantizar disponibilidad de la base de datos Mysql
* **Atributos de Calidad:**
Disponibilidad, Desempeño, Interoperabilidad, Confidencialidad, Reusabilidad
* **Justificación:**
Nodo esclavo para persistencia de la solución
