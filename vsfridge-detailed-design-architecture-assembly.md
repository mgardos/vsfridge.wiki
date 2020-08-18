#### Modulo Assembly

El siguiente diagrama presenta las clases y sus relaciones correspondientes al modulo:

![diagrama de clases del modulo assembly](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/mgardos/vsfridge/master/src/site/resources/design/class_diagram_assembly.puml)

A continuación se describe cada una de las interfaces y clases del diagrama:

__Interfaz FridgeBroker__

Define el comportamiento que permite desacoplar los componentes que facilitan el acceso a la heladera mediantes diversos protocolos y que presentan el estado de la heladera de la implementacion de la heladera en si. Coordina la comunicacion entre los componentes mencionados, dirigiendo pedidos de estado y acciones a la heladera, asi como devolviendo resultados y excepciones a los componentes que realizaron pedidos. A continuación se describen los metodos de la interfaz:

| Nombre del método | Propósito                                                              |
|-------------------|------------------------------------------------------------------------|
|                   |                                                                        |

__Interfaz FridgeStore__

Define el comportamiento para alojar heladeras virtuales, ya sea en forma temporal o permanente, asi como tambien recuperarlas para su utilizacion. A continuación se describen los metodos de la interfaz:

| Nombre del método | Propósito                                                              |
|-------------------|------------------------------------------------------------------------|
|                   |                                                                        |

__Interfaz FridgeState__

Define el comportamiento del estado de la heladera inteligente virtual, que es informado a otros componentes que realizan consultas a la heladera o hacen uso de la heladera. A continuación se describen los metodos de la interfaz:

| Nombre del método | Propósito                                                              |
|-------------------|------------------------------------------------------------------------|
|                   |                                                                        |

__Interfaz FridgeStateBuilder__

Define el comportamiento de la heladera inteligente virtual. A continuación se describen los metodos de la interfaz:

| Nombre del método | Propósito                                                              |
|-------------------|------------------------------------------------------------------------|
|                   |                                                                        |

__Interfaz FridgeUsage__

Define el comportamiento de la heladera inteligente virtual. A continuación se describen los metodos de la interfaz:

| Nombre del método | Propósito                                                              |
|-------------------|------------------------------------------------------------------------|
|                   |                                                                        |
