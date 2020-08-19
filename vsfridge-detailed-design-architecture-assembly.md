#### Modulo Assembly

El siguiente diagrama presenta las clases y sus relaciones correspondientes al modulo:

![diagrama de clases del modulo assembly](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/mgardos/vsfridge/master/src/site/resources/design/class_diagram_assembly.puml)

A continuación se describe cada una de las interfaces y clases del diagrama:

__Interfaz FridgeBroker__

Define el comportamiento que permite desacoplar los componentes que facilitan el acceso a la heladera mediantes diversos protocolos y que presentan el estado de la heladera de la implementacion de la heladera en si. Coordina la comunicacion entre los componentes mencionados, dirigiendo pedidos de estado y acciones a la heladera, asi como devolviendo resultados y excepciones a los componentes que realizaron pedidos. A continuación se describen los metodos de la interfaz:

| Nombre del método                  | Propósito                                                                                         |
|------------------------------------|---------------------------------------------------------------------------------------------------|
| registerFridgeAssembler(assembler) | Provee al broker una implementacion de un ensamblador, usado para construir heladeras             |
| registerFridgeStore(store)         | Provee al broker una implementacion de un almacen, usado para guardar instancias de heladeras     |
| useFridge(id, usage)               | Hace uso de una heladera identicada por _id_, segun esta definida por el uso definido por _usage_ |
| makeFridge(model)                  | Crea una heladera segun esta definida por la instancia de _model_ provista                        |
| discardFridge(id)                  | Desecha la heladera identificada por _id_ de manera que ya no estara disponible para ser usada    |

__Interfaz FridgeStore__

Define el comportamiento para alojar heladeras virtuales, ya sea en forma temporal o permanente, asi como tambien recuperarlas para su utilizacion. A continuación se describen los metodos de la interfaz:

| Nombre del método | Propósito                                                                              |
|-------------------|----------------------------------------------------------------------------------------|
| reclaim(id)       | Permite recuperar una heladera identificada mediante _id_ que fue previamente apartada |
| setAside(fridge)  | Devuelve la instancia de una heladera al almacen, de manera que este disponible para ser usado mas tarde |
| disassemble(id)   | Discards the fridge identified by _id_ so it is not longer available              |

__Interfaz FridgeState__

Define el comportamiento del estado de la heladera inteligente virtual, que es informado a otros componentes que realizan consultas a la heladera o hacen uso de la heladera. A continuación se describen los metodos de la interfaz:

| Nombre del método | Propósito                                                                |
|-------------------|--------------------------------------------------------------------------|
| isOpened()        | Informa si la puerta consultada de la heladera se encuentra abierta o no |
| isPlugged()       | Informa si la heladera se encuentra enchufada a la red electrica o no    |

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
