# Software para Departamento de Drenajes de Quetzaltenango
***
## Estructura y Contenido

* **Definición General del proyecto**
El proyecto consta de 2 aplicaciones que vendrían siendo parte de un sistema mayor para la dirección de drenajes, por orden de prioridad, la primera es la denominada “control de expedientes” y la segunda “control de padrón de usuarios”. Más adelante se determinarán las duraciones del desarrollo e implementación de cada una y de esta manera determinar si el actual proyecto abarcará las 2 aplicaciones o solo la del Control de Expedientes.
Es decir entonces que, el proyecto consta de 2 aplicaciones capaces de operar independientemente entre ellas, lo cual se implementa de forma óptima mediante una arquitectura orientada a servicios (SOA)

* **Especificación de requerimientos del proyecto**
En el presente documento se analizan 2 aplicaciones que vendrían siendo parte de un sistema mayor para la dirección de drenajes, por orden de prioridad, la primera es la denominada “control de expedientes” y la segunda “control de padrón de usuarios”. Más adelante se determinarán las duraciones del desarrollo e implementación de cada una y de esta manera determinar si el actual proyecto abarcará las 2 aplicaciones o solo la del Control de Expedientes.
Es decir entonces que, el proyecto consta de 2 aplicaciones capaces de operar independientemente entre ellas, lo cual se implementa de forma óptima mediante una arquitectura orientada a servicios (SOA)

* **Procedimientos de instalación y pruebas**
***
## Arquitectura del sistema

* **Diseño del modelo de datos**

![alt text][logo]

[logo]: https://www.python.org/static/opengraph-icon-200x200.png "Logo Title Text 2"

El directorio superior API-Usuarios/ es simplemente la carpeta contenedora del todo el proyecto. Su nombre no afecta a Django; por tanto podrías renombrarlo a otro que desees.

+ **manage.py:** Es una utilidad en línea de comandos que te permite interactuar con el proyecto Django de diversas formas. Puede leer muchos más detalles sobre el fichero manage.py en django-admin.py and manage.py (En inglés)
+ **Los subdirectorios** _APIExpedientes/_ y _APIUsuarios_ es el paquete real de Python para el proyecto. Su nombre es el paquete de Python que necesitaremos importar en el desarrollo de la aplicación.

+ **/__init__.py:** Este es un fichero vacío que dice a Python que este directorio debe ser considerado como un paquete de Python.

+ **subdirectorios/settings.py**: Fichero de configuración de nuestro proyecto Django.

+ **subdirectorios/urls.py:** En este fichero están las declaraciones de direcciones URL de nuestro proyecto Django; es como una “tabla de contenido” de la web generada por Django.

+ **subdirectorios/wsgi.py:** Es el punto de entrada para los servidores web compatibles con WSGI (Web Server Gateway Interface)

* **Descripción de procesos y servicios ofrecidos por el sistema**

servicios
* **Especificación técnica de la API**

| API Usuarios      |Conexión         | API Expedientes  |
| ------------- |:-------------:| -----:|
| Post    | > | Login |
| Auth     | <      |  Token |
| Post |>    |  Respuesta  |

| API Usuarios      |Conexión         | API Expedientes  |
| ------------- |:-------------:| -----:|
| Verificación    | < | Metodos |
| Json   | > | Obtener |
***
## Aspectos relevantes
#### Autores
#### Licencias
***
## Herramientas
***
## FAQs
+ **¿Qué demonios hago acá?**