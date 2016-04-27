# Implementación Características Variables

Características:

<table style="width:100%">
  <tr>
    <td>1 Blog</td>
    <td>??</td> 
  </tr>
  <tr>
    <td>2 Redes sociales</td>
    <td>??</td>
  </tr>
  <tr>
    <td>3 Mensajería</td>
    <td>??</td>
  </tr>
  <tr>
    <td>4 Reportes</td>
    <td>??</td>
  </tr>
  <tr>
    <td>5 Calificar servicios </td>
    <td>??</td>
  </tr>
</table>


Maven build profiles

1 Escenarios concretos:

Condition on constant:  Calificar servicios - Alejo
Binary replacement: (meter todo el blog en un jar) - Se hace sobre el POM - redes sociales
Multiple implementation of components: 
AspectosJ:  Blog 
Patrones (2) (vale uno que no resuelva variabilidad): login (factory, estrategy)
front, hacer un nuevo servicio con la configuración

2 Crear tres interfaces que respondan 

3 Bono por usar o que usen el módulo opcional 


Toca hacer que la app lea una configuración, no es el xml sino una lista de strings.  Se llama derivador y  puede ser un programa diferente que arme productos diferentes. Se puede cargar el list<String> en ejecuciòn o hacer properties derivado. O usar un template de maven.

Binary replacement, maven

Decorador para agregar funcionalidad de notificaciones, checkout + notificación/mensaje. Falta crear un if en el main, con un factory. Sirve para 2 o más  características concurrentes.

Factory, es una nueva clase con un case, en el main llegue el dato de la configuración, es una lista de strings.   Sirve para características excluyentes.

Strategy por ejemplo sirve para calcular los impuestos en diferentes paises, estrategia cobrar paquete o cobrar servicio (este no depende del archivo de configuración) (estrategias de pago, visa, pse)

REST

Opción 1 Encapsular un pedazo en el un jar y en maven hacerlo como una dependencia opcional, con jaxb un pom generico y se le agrega el add del dependenci, o usar arquetipos.
Opción 2 No registrar el recurso en Dropwizard.application, if
Opción 3 Usar aspectos para registar el recurso


--
#Flujo de la entrega final

1 Configurar en FeatureIDE<br>
2 Poner el archivo producto.conf en la carpeta data del proyecto derivador<br>
3 Correr sh derivador.sh<br>
4 mvn package<br>
5 Desplegar<br>
