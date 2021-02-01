Welcome to the Circuitos_Datos1 wiki!

Breve descripcion del problema:

  En el siguiente proyecto se desarrolla un simulador de circuitos electronicos el cual cuenta con dos componentes basicos de los circuitos, estos son: resistencias y fuentes de voltaje. Se puede simular un ciruito de la vida real e ir conectando componente con componente, una vez hecho el circuito se puede correr y el programa te muestra la informacion de voltaje y de amperaje del nodo que selecciones con el mouse. Tambien cuenta la opcion de exportar el circuito a un netlist e importar un netlist al programa para simularlo.
 
 
Diagrama de clases del proyecto.

![](https://lucid.app/publicSegments/view/ebc3cb7a-6bf3-4423-8a67-c643bb520582/image.png)


Descripción de las estructuras de datos desarrolladas.
  En este proyecto se le dio uso a las estructuras de datos listas, 

Descripción detallada de los algoritmos desarrollados.
  Para el proyecto se desarrollaron diferentes algoritmos de resolución, para su parte principal que encontramos en la parte de clases, se resolvieron problemas simples como crear resistencias, fuentes y cables por aparte. Se implementó la orientación a objetos para poder crear diferentes instancias, como se mencionó anteriormente por ejemplo las instancias de los componentes.
  Así mismo se implementaron algunos algoritmos básicos para la resolución de problemas un poco más simples, donde se planteaba por ejemplo la creación de la ventana principal, uno de los principales métodos utilizados en estas partes fue el descomponer los problemas en soluciones más pequeñas, así creando una pequeña solución de cada cosa para luego implementarla, se puede apreciar al crear la clase ventana, se implemetaron el ir creando peque;os canvas para ir configurando lo que se iba presentando.

Lecciones aprendidas, donde se describan los retos enfrentados por el equipo y la sugerencia de cómo gestionarlos en el futuro.
  Uno de los principales retos que se presentaron fue el uso de diferentes IDE, por lo que al inicio del proyecto se generaron muchos problemas y se trabajó por separado para luego unir los proyectos. A la hora de unirlos se presentaban errores, la sugerencia de este problema es el uso de algunos algunas herramientas de automatización de compilación. Tambien por otra parte se presentaron problemas a la hora de guardar archivos netlist en texto plano para luego acceder a los valores, por lo que se utilizo una libreria especial.
