# Implementación Características Variables

Características:

<table>
  <tr>
    <td>1 Blog</td>
    <td>Agregar Dependency / Proyecto aparte POM hijo</td> 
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
    <td>Aspecto / Anotaciones</td>
  </tr>
  <tr>
    <td>5 Calificar servicios </td>
    <td>Condition on constant</td>
  </tr>
</table>

<table>
  <tr>
    <td>1 aspecto o anotaciones más procesamiento</td>
    <td>Notificaciones -> Mensaje al inbox</td> 
  </tr>
  <tr>
    <td>2 patrones: 1 módulo, 1 core (documentación)</td>
    <td>redes sociales</td>
  </tr>
  <tr>
    <td>1 servicio rest</td>
    <td>blog</td>
  </tr>
  <tr>
    <td>1 condición sobre constante o variable</td>
    <td>calificación</td>
  </tr>
  <tr>
    <td>1 dependencia o modulo maven</td>
    <td>mensajería</td>
  </tr>
</table>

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
