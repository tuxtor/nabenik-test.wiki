# Bienvenidos al repositorio de prueba de Nabenik

En este repositorio hemos creado un nano-proyecto con las tecnologias basicas que usamos día con día, incluyendo

* Java EE 7
* Java 8
* CDI
* JAX-RS
* Maven
* WildFly

Para completar la prueba se deben realizar las siguientes tareas y modificaciones

1. Identificar la URL generada por HelloWorldEndpoint, este sera el servicio REST de la prueba
2. Comprobar que se reciban de parametros "marco", "polo" y el md5 al concatenar ambas cadenas (usar Bean Validation es un plus), y tambien comprobar que el md5 recibido coincida con un md5 generado por Java
3. Si el md5 coincide entregar una cantidad arbitraria de números enteros mayores que 50 (ya implementado) de forma ordenada (a implementar con Java 8)
4. Si el md5 no coincide entregar una cantidad arbitraria de números enteros menores que 50 de forma ordenada (a implementar con Java 8)

Posteriormente:

1. Escriba una aplicación Web con AngularJS 1.0, que permita ingresar los parametros y muestre el resultado. La aplicación debe generarse respetando la estructura de proyectos war
2. Escriba una aplicación Android que permita ingresar los parametros y muestre el resultado.

Y por ultimo:

1. Respetando las caracteristicas de [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/) genere un feature denominado "test"
2. Envie un pull request con su solución, incluya en el README del proyecto una URL a su repositorio con la aplicación Android

**Para cualquier duda comunicarse a vorozco@nabenik.com**