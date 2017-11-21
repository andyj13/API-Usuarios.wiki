# Aplicación Web para el Departamento de Drenajes de Quetzaltenango
***
## Descripción General

### **Definición General del proyecto**
La dirección de drenajes y alcantarillados del municipio de Quetzaltenango realiza tareas que implican la manipulación de grandes cantidades de información y documentos que están relacionados con proyectos a realizarse en el municipio de Quetzaltenango y con los pobladores que hacen uso de la red de drenajes al ser titulares de un domicilio.
Al empezar a percibir la poca facilidad para manejar esta gran cantidad de información en papel y en archivos físicos, empieza también a surgir la necesidad y la idea de implementar una solución que optimice la administración de toda la información y documentos permitiendo que toda la información quede almacenada de forma sistemática pudiendo realizar búsquedas y consultas de los registros almacenados, así como también almacenar más información de forma ordenada y entendible.
Es tal el motivo del actual documento, donde se analizan y estudian las implicaciones que lleva en cuanto a tiempo, posibles soluciones, diseños, etc. de la realización de este proyecto, por medio del cual se busca suplir las necesidades ya mencionadas y que se presentan en Dirección de Drenajes y Alcantarillados.


### **Especificación de requerimientos del proyecto**
En el presente documento se analizan 2 aplicaciones que vendrían siendo parte de un sistema mayor para la dirección de drenajes, por orden de prioridad, la primera es la denominada “control de expedientes” y la segunda “control de padrón de usuarios”. Más adelante se determinarán las duraciones del desarrollo e implementación de cada una y de esta manera determinar si el actual proyecto abarcará las 2 aplicaciones o solo []()a del Control de Expedientes.
Es decir entonces que, el proyecto consta de 2 aplicaciones capaces de operar independientemente entre ellas, lo cual se implementa de forma óptima mediante una arquitectura Rest.

## **Procedimientos de instalación y pruebas**
### Implementación
#### **Instalación de Red**
+ **Servidor** Físico, que tenga instalado un sistema operativo, donde se almacenará la aplicación de drenajes, y sea accedida a través de la red. Es la parte
central de todo el sistema, donde los usuarios acceden para almacenar información.

+ **Ordenadores** Se requieren cuatro computadoras que se distribuirán para la administración de la aplicación web (Director, secretario, jefaturas).

+ **Tarjetas o placas de interfaz de red** Las cuatro computadoras se deben conectar a la red de internet, por lo que debe contar con una tarjeta de red en cada uno de los equipos.

+ **Sistema de cableado**

+ **Routers y bridges** Se utiliza de acuerdo a la distribución de red con la que cuenta actualmente la municipalidad, para conectarse a la red más cercana y evitar la pérdida de conexión, debido a la capacidad del cable.

#### Topología de red
La Municipalidad de Quetzaltenango cuenta con veintiún departamentos, que son parcial y totalmente independientes de otros; de esta manera cada una de las áreas está contenida en un segmento de red que es administrada desde el centro de informática.
Las restricciones de acceso se hacen de acuerdo al tipo de trabajo que realiza cada
una de estas áreas.

La topología actual es tipo **árbol**, permitiendo la correcta distribución de cada departamento y la rápida comunicación entre los departamentos que comparten información complementaria.

***
## Arquitectura del sistema

### **Diseño del modelo de datos**
#### Aspectos Generales
Tecnologías utilizadas y/o lenguajes de programación.
* HTML
* Python
* Apache
* JavaScript

![alt text][logo]

[logo]: https://www.python.org/static/opengraph-icon-200x200.png


El directorio superior API-Usuarios/ es simplemente la carpeta contenedora del todo el proyecto. Su nombre no afecta a Django; por tanto es posible renombrarlo con el nombre que el usuario desee.

+ **manage.py:** Es una utilidad en línea de comandos que permite interactuar con el proyecto Django de diversas formas. Se pueden leer muchos más detalles sobre el fichero manage.py en django-admin.py and manage.py (En inglés)
+ **Los subdirectorios** _APIExpedientes/_ y _APIUsuarios_ es el paquete real de Python para el proyecto. Su nombre es el paquete de Python que se necesita importar en el desarrollo de la aplicación.

+ **/__init__.py:** Este es un fichero vacío que dice a Python que este directorio debe ser considerado como un paquete de Python.

+ **subdirectorios/settings.py**: Fichero de configuración del proyecto de Django.

+ **subdirectorios/urls.py:** En este fichero están las declaraciones de direcciones URL del proyecto Django; es como una “tabla de contenido” de la web generada por Django.

+ **subdirectorios/wsgi.py:** Es el punto de entrada para los servidores web compatibles con WSGI (Web Server Gateway Interface)

### **Descripción de procesos y servicios ofrecidos por el sistema**


### **Especificación técnica de la API**
#### App Padrón de Usuarios
El objetivo que tendrá esta aplicación dentro de la dirección será el de facilitar el manejo de la información de los usuarios de la red de drenajes del municipio. Es decir automatizar tareas como registrar usuarios, hacer consultas de dichos usuarios, también llevar registro de las denuncias que se hacen con respecto al uso indebido del drenaje y también de reportes que se generan.

**Módulos de la Aplicación**
+ Listado de Usuarios
+ Búsqueda de Usuarios
+ Información sobre Usuarios
+ Denuncias
+ Reportes

| API Usuarios      |Conexión         | API Expedientes  |
| ------------- |:-------------:| -----:|
| Post    | > | Login |
| Auth     | <      |  Token |
| Post |>    |  Respuesta  |

| API Usuarios      |Conexión         | API Expedientes  |
| ------------- |:-------------:| -----:|
| Verificación    | < | Metodos |
| Json   | > | Obtener |


#### App Control de Expedientes
La aplicación tiene como objetivo automatizar las tareas conscernientes al registro y manejo de los expedientes de las solicitudes de proyecto, asegurando la confidencialidad, disponibilidad e integridad de la información.

**Módulos de la Aplicación**
+ Auntenticacion del Usuarios
+ Creación de Expedientes
+ Edición de Expedientes
+ Búsqueda de Expedientes
+ Autorización de Expedientes
+ Reportes

#### **EndPoints**
Respondiendo a la forma de comunicarse de una aplicación REST, se definieron los siguientes EndPoints:

+ **Agregar usuarios**
(expedientes/user)

	POST
	{
		“username”:”paquito”,

		“password”:”1234”,

		“rol”:{“pk”:1},

		“email”:”correo”,

		“is_active”:1,

		“codigo”:”EXP005”
	}

El codigo es tipo varchar(6)

+ **Login**
(/expedientes/user/login)

POST: Usuario, contraseña
{

	"username":"Lucia",

	"password":"1234"

}


Respuesta : Token, id de usuario, username, tipo de usuario( secretaria, jefatura, director, asistente)
{

    "rol": "Usuario",

    "success": true,

    "token": "TOKENEXP006",

    "id": 6

    “username”: “Lucia”    
}

+ **logout**
(/expedientes/user/logout/)

POST: Token

{

		“token”:”TOKENEXP006”

{

Respuesta: satisfactorio o no

{

			"success": true

}



+ **No leidos**
(/expedientes/expediente/noleidos/)

POST: Token

{

		“token”:”TOKENEXP006”

{

GET:
	Respuesta: número de expedientes no leídos de un solo usuario.

{

   		"numero": 2

}

+ **Marcar como leído**
(/expedientes/expediente/2/leido/)

POST: Token

{

		"token":”token”

}

Respuesta: satisfactorio o no
	{

   		"success": true
}

+ **Expediente**
(/expedientes/expediente/informacion/<id_expediente>/)
POST ó GET: Token
	{
		"token":”token”
}

En caso de GET, enviar el token en el header. Ejemplo en Postman
GET /expedientes/expediente/informacion/1 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Beared TOKENEXP006

Respuesta: informacion de expediente según tabla de la bd

POST: toda la información de la tabla de expediente
(/expedientes/expediente/nuevo)

	Respuesta: exitoso o no

PUT: toda la información de la tabla expediente
(/expedientes/expediente/<id_expediente>/editar)

	Respuesta: exitoso o no


+ **Requisitos**

GET: id de expediente

(/expedientes/requisito/expediente/<id_expediente>/informacion)

	Respuesta: lista de todos los requisitos del expediente

POST: toda la información para un nuevo requisito
(/expedientes/requisito/expediente/<id_expediente>/crear)

	Respuesta: exitoso o no

PUT: toda la información para modificar un requisito
(/expedientes/requisito/expediente/<id_expediente>/editar/<id_requisito>)

	Respuesta: exitoso o no

+ **Observaciones**

GET: id de expediente
(/expedientes/observacion/expediente/<id_expediente>/informacion)

	Respuesta: listado de observaciones del expediente

POST: información para crear una nueva observación
(/expedientes/observacion/expediente/<id_expediente>/crear)

	{
		"token":”token”,
		“observacion”:”hola”
	}

	Respuesta: exitoso o no

+ **Transferencias**

GET: id de expediente
(/expedientes/actualizacion/expediente/<id_expediente>/trasnferencias)

	Respuesta: listado de actualizaciones del expediente

POST: información para crear la actualización
(/expedientes/actualizacion/expediente/<id_expediente>/crear)

	Respuesta: exitoso o no

PUT: información para modificar en una actualización
(/expedientes/actualizacion/expediente/<id_expediente>/editar/<id_actualizacion>)

	Respuesta: exitoso o no

+ **Autorizado**

PUT: id de expediente
(/expedientes/expediente/2/autorizar/)

	Respuesta: exitoso al marcar expediente como completado

+ **Búsqueda**

(/expedientes/expediente/busqueda/<numero_pag>/)

GET: string que va a buscar en todos los campos del expediente

	Respuesta: informacion completa de los expedientes encontrados

+ **Búsqueda rápida**

(/expedientes/expediente/busquedarapida/<id_expediente>/)

GET: No. de expediente

	Respuesta: estado actual,  tipo, remitente, fecha de ingreso, firma

+ **Estados**

GET: id de expediente
(/expedientes/estado/expediente/<id_expediente>/estados)

	Respuesta: listado de estados del expediente

POST: información para crear el estado
(expedientes/estado/expediente/<id_expediente>/crear)

	Respuesta: exitoso o no

+ **Roles**
	(/expedientes/rol/usuarios/)

	GET:

		Respuesta: Lista de todos los usuarios con su rol, datos: nombre de usuario y rol

+ **Aceptar**
	(/expedientes/expediente/2/aceptar/)

	GET:
		Respuesta: exitoso o no al marcar expediente como aceptado

+ **Confirmar**
	(/expedientes/expediente/2/confirmar/)

	GET:
		Respuesta: exitoso o no al actualizar la fecha de recibido de la última transferencia del expediente

+ **Bandeja de entrada**


	POST: (/expedientes/expediente/inbox/)
		Body
			{
				“token”:”TOKENEXP006”
			}

		Respuesta: número de expedientes en la “bandeja de entrada” de un usuario
			{
		   		{
						"id": 3122, //Numero del expediente (NO es el ID)
						“user”: “sixpack”, //El usuario que transfirió el expediente
						“subjet”: “nullam ac”, //El motivo por el cual se transfirió el expediente
						“date”: “20/10/2017” //La fecha en que fue transferido
					},

		     {
						"id": 4332,
						“user”: “brandor”,
						“subjet”: “nullam ac purus faucibus ornare suspendisse”,
						“date”: “31/10/2017”
				},

		“META”: {
				“datos”:total de expedientes del usuario de la bandeja de entrada,
			“pagina”: numero de pagina,
			“total pag”: numero total de expedientes por página,
			}
		}


+ **Bandeja de transferidos**

	POST: (/expedientes/expediente/transferidos/)

		Body
			{
				“token”:”TOKENEXP006”
			}

		Respuesta: número de expedientes en la “bandeja de entrada” de un usuario

			{
		   		{
						"id": 3122, //Numero del expediente (NO es el ID)
						“user”: “sixpack”, //El usuario que transfirió el expediente
						“subjet”: “nullam ac”, //El motivo por el cual se transfirió el expediente
						“date”: “20/10/2017” //La fecha en que fue transferido
						“state”: 1 //Valor booleano para saber si está leido o no (0 no leido, 1 leido
				 },
				{
					"id": 4332,
					“user”: “brandor”,
					“subjet”: “nullam ac purus faucibus ornare suspendisse”,
					“date”: “31/10/2017”
					“state”: 0
				},

		“META”: {
				“datos”:total de expedientes del usuario de la bandeja de entrada,
				“pagina”: numero de pagina,
				“total pag”: numero total de expedientes por página,
			}
		}


### Autenticación

**Autenticación con JSON Web Tokens**  
El estándar para este tipo de autenticación es utilizar JSON Web Tokens (JWT). Cada petición HTTP que haga el usuario va acompañada de un Token en la cabecera. Este Token no es más que una firma cifrada que permite a nuestro API identificar al usuario.


#### Seguridad

Actualmente internet tiene todo tipo de información al alcance de las personas. Esto es una gran ventaja y es reflejo de lo que la era de la información representa para la humanidad. Sin embargo, también existe software malicioso y algunas formas en las que personas roban identidades, husmean información y “hackean” sitios.
Por lo tanto, el desarrollador web debe implementar seguridad, lo que es cada vez más difícil ya que, al encontrar los atacantes una sola vulnerabilidad, se pone en riesgo la información.
Django intenta mitigar esta dificultad. Está diseñado para proteger las aplicaciones automáticamente de muchos de los errores de seguridad comunes que cometen los nuevos (e incluso los experimentados) desarrolladores Web. Aun así, es importante entender de qué se tratan dichos problemas y cómo es que Django los soluciona y proporciona seguridad.
Django toma en cuenta algunos de los ataques y métodos para vulnerar una aplicación web:

+ **Django vs Inyección SQL**

	Como sabemos, es un ataque en el cual se insertan algunos códigos arbitrarios de SQL en GET/POST o URLs.
La API de base de datos de Django permite escapar de todos estos parámetros especiales de SQL, de acuerdo a las convenciones de uso de comillas del servidor de base de datos que se esté usando (por ejemplo PostgreSQL o MySQL).
Django provee funciones (como por ejemplo django.db.backend.quote_name, la cual escapará el identificador de acuerdo al esquema de uso de comillas de la base de datos actual).

+ **Django vs Cross-site Request Forgery**

	Llamado en español Falsificación de peticiones inter-sitio, sucede cuando un sitio web malicioso engaña a los usuarios y los induce a visitar una URL desde un sitio ante el cual ya se han autenticado (sacando provecho de su condición de usuario ya autenticado).
Django incluye herramientas para protegerse ante este tipo de ataques, a partir del paquete “django.contrib.csrf”.
El paquete django.contrib.csrf contiene un solo módulo: middleware.py. Este módulo contiene una clase middleware Django: CsrfMiddleware la cual implemente protección contra este tipo de ataques.
Para activar la protección  agregar ‘django.contrib.csrf.middleware.CsrfMiddleware’  a la variable de configuración MIDDLEWARE_CLASSES en el archivo de configuración.

+ **Django vs Session forging/hijacking**

	Es una clase general de ataques sobre los datos de sesión de un usuario. Puede ser un ataque tipo man-in-the-middle (espiando datos de sesión mientras se viaja en una red), sesión forging (falsificando sesión simulando ser otro usuario), ataque de falsificación de cookies (que en teoría no deberían ser modificables).
Una forma de evitar esta vulnerabilidad es evitar que las URLs contengan información de las sesiones. Esto es algo de lo que el framework de Django simplemente no permite, por lo que está cubierta dicha vulnerabilidad.
Además, el framework de Django no permite almacenar datos en cookies de forma directa (request.session).
Cabe destacar que, además, Django incluye protección contra un ataque de sesiones de fuerza bruta. Los identificadores de sesión se almacenan como hashes (en vez de números secuenciales) lo que previene un ataque por fuerza bruta. Un usuario siempre obtendrá un nuevo  identificador de sesión si intenta usar uno no existente, lo que previene la session fixation.

+ **Otros recursos de seguridad de Django**

	Además, Django cuenta con otras herramientas que permiten asegurar las aplicaciones, tales como:

	+ **Funciones de mail incluidas en Django (django.core.mail)**, que no permiten saltos de línea en ninguno de los campos usados para constuir cabeceras (direcciones de y para, más asunto). Todas ellas manejadas por una excepción (BadHeaderError).
	+ **Atributo ModelAdmin.readonly_fields en su administración.** Esto permite visualizar los campos del modelo (model Fields) y atributos del modelo (Atributes Field). Esto para evitar una vulnerabilidad de uso de ataques exploit XSS. Así que, cada atributo del modelo utilizado como readonly_fields que no forma parte de los campos del modelo, dejará de ser escapado incluso si este atributo no está marcado como seguro (safe).



***
## Aspectos relevantes

### Autores
![alt text](http://idgt.url.edu.gt/guatemalamemoriaviva/wp-content/uploads/logo_universidad_rafael_landivar.png)

Universidad Rafael Landivar, Campus Quetzaltenango, facultad de Ingeniería, carrera de Ingeniería en informática y sistemas.

Estudiantes del X ciclo.

Curso: Proyectos de ingeniería en informática y sistemas II.

Catedrático: Ing. Dhaby Xiloj.

Director del proyecto: Kevin Velásquez.

Director de backend: Andy Velásquez.

Director de frontend: Raúl Espinoza.


### Licencias
**GPL**
Es la licencia de derecho de autor más ampliamente usada en el mundo del software libre y código abierto,y garantiza a los usuarios finales (personas, organizaciones, compañías) la libertad de usar, estudiar, compartir (copiar) y modificar el software.

La *aplicación web* trabajará bajo los acuerdos y condiciones de GPL, ya que este permite a
terceros poder aportar y hacer crecer la plataforma, en caso de que el grupo decida, podría
liberar el código fuente para que sea utilizado por otros gobiernos.
***
## Herramientas
### Maquetación

**NodeJS**


![alt text](https://camo.githubusercontent.com/b6ba9075a54c192efc59bba53c92e7c23ec8cfe8/68747470733a2f2f63646e2e7261776769742e636f6d2f67696c626172626172612f6c6f676f732f653762316463323636366333646162653663313237366162643061373637623665626436616634332f6c6f676f732f6e6f64656a732d69636f6e2e737667 "")


El entorno de programación basado en Javascript , se está convirtiendo en un habitual entre los programadores de aplicaciones que quieren rentabilizar al máximo sus horas de código, y es que su entrada y salida de datos en arquitectura orientada a objetos y su nivel de programación desde la capa de servidor, hace de este entorno un muy versátil herramienta de desarrollo.

+  **Instalación**

  `apt-get install Python`

  `apt-get update`

  `apt-get upgrade`

  Descargar el compreso de NodeJS

  `tar xfz node-v0.10.18.tar.gz`

  `cd node-v0.10.18/`

  `./configure`

  `make install`

**Yeoman**

![alt text](https://avatars0.githubusercontent.com/u/1714870?s=200&v=4 "")


+ Yeoman es un conjunto de herramientas compuesto por Yo, Bower y Grunt , con el que se puede tener en menos de 5 minutos el esqueleto de tu proyecto web.
+ La instalación de Yeoman es muy sencilla, pero como requisito debemos de tener instalado Node.js y NPM .
+ **Instalación**

  `npm install -g yo bower grunt-cli `

+ **Generador** una vez finalizado el proceso de instalación, para poder crear nuestro primer esqueleto lo primero que tenemos que hacer es instalar uno de los muchos generadores que tenemos disponibles , busca y elige el que más se acerque a las necesidades de tu proyecto para crear el contenido.
  `npm install -g generator-webapp `

+ **Creando proyecto** Creando estructura de proyecto:

  `mkdir /home/tuUsuario/nuevoProyecto`

  `cd /home/tuUsuario/nuevoProyecto  `

  Ejecutamos el generador

  `yo miwebapp  `


#### Editores de texto


**Atom**

![alt text](https://discourse-cdn-sjc1.com/business/uploads/github_atom/490/d8548f4ce56f1599.png "")


Editor de texto moderno, accesible, edición multiplataforma, gestor de paquetes
incorporado, ayuda en la escritura de código con autocompletado inteligente y flexible,
buscador de archivos, división de interfaz en varios paneles, busca, ve y reemplaza texto en
un archivo o en todo el proyecto. Es una aplicación de escritorio integrado con HTML,
JavaScript, CSS y Node.js.

 +  **Instalación** Se direcciona a la pagina y se descarga el archivo para luego usar un gestor de paquetes e instalarlo.

 [Link a página oficial de Atom ](https://atom.io/)

***
## FAQs

![alt text](https://d30y9cdsu7xlg0.cloudfront.net/png/60319-200.png "")

+ **¿Qué necesito para instalar mi aplicación?**

 
