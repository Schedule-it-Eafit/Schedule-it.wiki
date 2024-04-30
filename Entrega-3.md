# Diagrama de Despliegue
![Despliegue](https://github.com/Schedule-it-Eafit/Schedule-it/assets/133360368/7aa695ba-f1cf-4c49-abd3-6a3bb04a8422)

##  Cliente: Representa los dispositivos desde los cuales los estudiantes acceden a la aplicación. Pueden utilizar navegadores como Chrome, Brave o Microsoft Edge.
##  Firebase Web: Es una plataforma de Google que proporciona varios servicios en la nube, como autenticación de usuarios, bases de datos en tiempo real y hosting de aplicaciones web. En este contexto, se podría utilizar para manejar la autenticación de los usuarios (estudiantes) y almacenar datos en tiempo real, como los horarios de evaluaciones.
## Cloud Run Django API (DRF): Cloud Run es un servicio de Google Cloud que permite ejecutar contenedores de manera escalable y sin servidor. Aquí se está utilizando para alojar una API Django creada con Django REST Framework (DRF). Esta API probablemente proporciona funcionalidades como acceso a datos y lógica de negocio relacionada con la gestión de evaluaciones y horarios.
##  Screen Manager Configuration: Este componente podría estar relacionado con la configuración de las pantallas o vistas de la aplicación.
##  Application (Aplicación): Este es el núcleo de la aplicación, posiblemente desarrollada con Django, un marco web de Python. Esta aplicación interactúa con otros componentes como Cloud SQL y Cloud Storage.
##  Cloud SQL: Es un servicio de Google Cloud que ofrece bases de datos relacionales en la nube. Aquí se almacenan y gestionan los datos importantes para la aplicación, como los horarios de evaluaciones y la información de los estudiantes.
##  Cloud Storage Static Content: Este servicio de Google Cloud se utiliza para alojar contenido estático, como archivos CSS, JavaScript, imágenes, etc. Es probable que se utilice para almacenar los archivos necesarios para la interfaz de usuario de la aplicación.

La aplicación utiliza una arquitectura basada en la nube, aprovechando servicios como Firebase, Cloud Run, Cloud SQL y Cloud Storage para proporcionar a los estudiantes la capacidad de agendar y gestionar sus evaluaciones de manera eficiente a través de una interfaz web.

# Diagrama de Componentes
![Componentes](https://github.com/Schedule-it-Eafit/Schedule-it/assets/133360368/c7b382e7-0c29-4aab-b713-b7380eed7bf1)
![DComponentes](https://github.com/Schedule-it-Eafit/Schedule-it/assets/133360368/54ad300e-f80a-4e40-9acd-b92946572fab)

Diseñado para gestionar la interacción entre profesores, estudiantes, materias, evaluaciones y eventos relacionados con el tiempo a través de un componente de calendario. Esto sugiere que es un sistema educativo o académico que facilita la gestión de información y actividades relacionadas con el ámbito educativo.

# Modelo Relacional
![Data model](https://github.com/Schedule-it-Eafit/Schedule-it/assets/133360368/c24cc80c-051d-452a-8d38-78ca27d0ab2b)

Se muestra como se relaciona cada entidad para que pueda haber un correcto funcionamiento de la aplicación web.


# Logo
![logo](https://github.com/Schedule-it-Eafit/Schedule-it/assets/133360368/78d5282a-3df8-43ac-8582-b14b70ad608d)


# Repositorio
https://github.com/Schedule-it-Eafit/Schedule-it


# Video
https://www.youtube.com/watch?v=nuk0su7YIO8


# Project Management
Para la entrega #3 hemos avanzado diferentes funciones en equipo, se decidió que es mejor un desarrollo grupal al individual, ya que podemos avanzar de una manera más fluida.
Se desarrolló la implementación de las características del calendario, además de empezar con la vinculación de la API a nuestra página web.
se está planeando cómo se va a atacar el frontend y el desarrollo visual de este utilizando tecnologías como bootstrap, JavaScript y CSS, las cuales nos darán una mejor visualización al usuario. Ademas, hemos desarrollado los mapas pedidos para la entrega junto con el logo de nuestro proyecto schedule-it. 
Se han tenido reuniones semanales para ver progreso y evaluar los siguientes puntos a entregar.
Se actualizó el repositorio con la carpeta para que todos, en caso de perder algún documento, lo tengan ahí y solo sea descomprimir la carpeta 
