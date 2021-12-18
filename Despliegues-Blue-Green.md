Tomado de

Jayendra's Cloud Certification Blog

[AWS Blue Green Deployment - Certification](https://jayendrapatil.com/aws-blue-green-deployment/#google_vignette)

# Tabla de Contenido

* [Despliegues Blue Green en AWS](#despliegues-blue-green-en-aws)
> * [Servicios AWS](#servicios-aws)
> * Técnicas de Despliegue
> * Laboratorios
> * Preguntas de Práctica Certificación AWS

# Despliegues Blue Green en AWS

* Los despliegues Blue/Green proporcionan liberaciones casi sin indisponibilidad y capacidades de roll back
* Los despliegues Blue/Green funcionan cambiando el trafico entre dos entornos idénticos que ejecutan dos versiones diferentes de la aplicación.
  * El Blue representa el entorno de la versión actual de la aplicación que atiende el trafico en producción
  * En paralelo, el Green es el entorno que se encuentra corriendo una versión diferente de la aplicación
  * Una vez se encuentre listo y probado el entorno Green, el trafico de producción es redireccionado del entorno Blue al Green.
  * Si se identifica un problema, puede hacer roll back revirtiendo el tráfico nuevamente al entorno Blue. 

# Servicios AWS

## Route 53

* Route 53 es un servicio de DNS altamente disponible y escalable que direcciona las peticiones de los usuarios.
* Route 53 con su servicio DNS permite a los administradores dirigir el trafico por una sencilla actualización de los registros DNS en la zona de hospedaje.
* TTL puede ser ajustado para los registros de los recursos sean pequeños permitiendo que los cambios en los registros sean propagados rápidamente a los clientes.

## Elastic Load Balancing

* El balanceo de carga dustribuye el tráfico entrante de la aplicación a través de instancias EC2
* El balanceador escalada respondiendo a la solicitudes entrantes, realiza verificaciones healt checking de los recursos Amazon EC2, y naturalmente se integra con otras herramientas WAS, como Auto Scaling.
* ELB también ayuda a realizar helath checks de las instancias EC2 para dirigir el tráfico solo a las intancias saludables.

## Auto Scaling
* El Auto Scaling permite diferentes versiones en la configuración, es quien define las plantillas usadas para lanzar las instancias EC2, para ser asociadas a un grupo de auto-escalamiento y habilidtar los despliegues blue/green.

* Las politicas de terminación y el estado Standby de Auto Scaling le permiten al desliegue Blue/Green
  * Politicas de terminación en los grupos de auto escalamiento para determinar cuales instancias EC2 remover durante la acción de escalamiento.
  * El Auto Scaling también permite colocar las instancias en un estado Standby, en lugar de terminarlas, que ayuuda a un roll back rápido cuando es necesario.
* Auto Scaling con Elastic Load Balancing pueden ser usados para balancear y escalar el tráfico.

## OpsWorks
* OpsWorks tiene el concepto de Stacks, que son agrupamientos logicos de recursos de AWS con un proposito común y logicamente deben ser manejados juntos 
* Los Stacks están hechos de una o más capas, cada capa representa un consjunto de instancias EC2 que sirven a un proposito particular, como hospedaje a base de datos o sirviendo a aplicaciones.
* OpsWorks simplifica el clonado de stacks completos cuando se preparan entornos Blue_/Greeen.

## Cloud Formation

* CloudFormation ayuda a describir los recursos de AS a través de plantillas en JSON o YAML y proporciona capacidades de automatización para el aprovisionamiento  de entornos blue/green y facilitando actualizaciones para el cambio de trafico, ya sea a través de Route 53 DNS, Elastic Load Balancing, etc.
* CloudFormation proporciona una estrategia de infraestructura como código, donde la infraestructura es aprovisionada y administrada usando código y técnicas de despligue de software, así como control de versionamiento y la integración continua, de mannera similar a como es tratado el código de una aplicación.

## CloudWatch

* El monitoreo de CloudWatch puede proveer una detección temprana de anomalias en un despligue blue/green.

# Técnicas de Despliegue

## DNS Routing usando Route 53

* El servicio DNS de Route 53 puede ayudar a cambiar el tráfico de el entorno Blue al entorno Green y viceversa, si es necesario un roll back.
* Rout 53 puede ayudar a cambiar el tráfico completamente o a través de una distribución de pesos.
* Distribución de pesos
  * Ayuda a distribuir un porcentaje del tráfico para que vara al entorno green y gradualmente actualiza los pesos hasta que el entorno green lleva todo el tráfico de producción.
  * Provee la habilidad de realizar un análisis Canary donde un pequeño porcentaje del tráfico productivo es colocando en un nuevo entorno.
  * Ayuda a administrar el costo usando auto escalamiento para las instancias a escalar basado en la demanda actual.
* Route 53 puede manejar direcciones Públicas o IP elásticas, Elastic Load Balancing, Capas Web de entornos Elastic Beanstalk, etc.



![DNS Routing usando Route53](https://jayendrapatil.com/wp-content/uploads/2017/03/Screen-Shot-2018-04-01-at-12.25.05-PM.png)


## Auto Scaling Group Swap Behind Elastic Load Balancer 

![Auto Scaling Group Swap Behind Elastic Load Balancer](https://jayendrapatil.com/wp-content/uploads/2017/03/AWS-Blue-Green-Deployment-Auto-Scaling-Group.png)

