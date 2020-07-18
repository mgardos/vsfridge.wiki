# Heladera Inteligente Virtual

## Diseño detallado

### Arquitectura

#### Modulo Core

El siguiente diagrama presenta las clases y sus relaciones correspondientes al modulo:

![diagrama de clases del modulo core](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/mgardos/vsfridge/master/src/site/resources/design/class_diagram_core.puml)

A continuación se describe cada una de las interfaces y clases del diagrama:

__Interfaz SmartFridge__

Define el comportamiento de la heladera inteligente virtual.

| Nombre del método | Propósito                                                              |
|-------------------|------------------------------------------------------------------------|
| turnOn            | Enciende la heladera                                                   |
| open(id)          | Abre la puerta de la heladera identificada por _id_                    |
| put(product)      | Permite introducir el alimento _product_ en el interior de la heladera |
| take(product)     | Permite tomar el alimento _product_ del interior de la heladera        |
| close(id)         | Cierra la puerta de la heladera identificada por _id_                  |
| turnOff           | Apaga la heladera                                                      |

__Interfaz FridgeDoor__

...

__Interfaz FridgeDoors__

...

__Interfaz FridgeShelf__

...

__Interfaz FridgeShelves__

...

__Interfaz Sensor__

...

__Interfaz Sensors__

...

