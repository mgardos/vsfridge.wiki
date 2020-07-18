# Heladera Inteligente Virtual

## Diseño detallado

### Arquitectura

#### Modulo Core

El siguiente diagrama presenta las clases y sus relaciones correspondientes al modulo:

![diagrama de clases del modulo core](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/mgardos/vsfridge/master/src/site/resources/design/class_diagram_core.puml)

A continuación se describe cada una de las interfaces y clases del diagrama:

__Interfaz SmartFridge__

Define el comportamiento de la heladera inteligente virtual. A continuación se describen los metodos de la interfaz:

| Nombre del método | Propósito                                                              |
|-------------------|------------------------------------------------------------------------|
| turnOn            | Enciende la heladera                                                   |
| open(id)          | Abre la puerta de la heladera identificada por _id_                    |
| put(product)      | Permite introducir el alimento _product_ en el interior de la heladera |
| take(product)     | Permite tomar el alimento _product_ del interior de la heladera        |
| close(id)         | Cierra la puerta de la heladera identificada por _id_                  |
| turnOff           | Apaga la heladera                                                      |

__Interfaz FridgeDoor__

Define el comportamiento de una puerta de heladera inteligente virtual. A continuación se describen los metodos de la interfaz:

| Nombre del método | Propósito                                                                |
|-------------------|--------------------------------------------------------------------------|
| isOpened()        | Permite consultar si la puerta se encuentra abierta                      |
| open()            | Abre la puerta                                                           |
| close()           | Cierra la puerta                                                         |
| timeElapsed()     | Permite consultar el tiempo transcurrido desde que la puerta fue abierta |
| timesOpened()     | Permite consultar el número de veces que la puerta fue abierta           |

__Interfaz FridgeDoors__

Define el comportamiento de un contenedor de puertas. Dado que una heladera suele disponer de más de una puerta, un contenedor de puertas facilita el acceso a las mismas. A continuación se describen los metodos de la interfaz:

| Nombre del método | Propósito                                                                   |
|-------------------|-----------------------------------------------------------------------------|
| addDoor(door)     | Agrega la puerta _door_ al contenedor                                       |
| hasDoors()        | Permite consultar si el contenedor contiene alguna puerta                   |
| size()            | Permite consultar la cantidad de puertas que aloja el contenedor            |
| capacity()        | Permite consultar la cantidad de puertas que el contenedor puede alojar     |
| hasCapacity()     | Permite consultar si el contenedor dispone de capacidad para alojar puertas |

__Interfaz FridgeShelf__

Define el comportamiento del estante de la heladera inteligente virtual. A continuación se describen los metodos de la interfaz:

| Nombre del método       | Propósito                                                        |
|-------------------------|------------------------------------------------------------------|
| hasCapacityForSensors() | Permite consultar la capacidad del estante para atachar sensores |
| hasSensors()            | Permite consultar si el estante dispone de sensores atachados    |
| addSensor(sensor)       | Agregar el sensor _sensor_ al estante                            |

__Interfaz FridgeShelves__

Define el comportamiento de un contenedor de estantes. Dado que una heladera suele disponer de más de un estante, un contenedor de estantes facilita el acceso a los mismos. A continuación se describen los metodos de la interfaz:

| Nombre del método | Propósito                                                                    |
|-------------------|------------------------------------------------------------------------------|
| addShelf(shelf)   | Agrega el estante _shelf_ al contenedor                                      |
| hasShelves()      | Permite consultar si el contenedor contiene algún estante                    |
| size()            | Permite consultar la cantidad de estantes que aloja el contenedor            |
| capacity()        | Permite consultar la cantidad de estantes que el contenedor puede alojar     |
| hasCapacity()     | Permite consultar si el contenedor dispone de capacidad para alojar estantes |

__Interfaz Sensor__

Define el comportamiento de los sensores utilizados por la heladera inteligente virtual para detectar cambios. A continuación se describen los metodos de la interfaz:

| Nombre del método      | Propósito                                                                              |
|------------------------|----------------------------------------------------------------------------------------|
| sense(object)          | Observa el objecto _object_ para detectar cambios en propiedades observables del mismo |
| sensedValuesIterator() | Genera un iterador para acceder a los valores sensados por el sensor                   |
| enable()               | Habilita el sensor a sensar                                                            |
| disable()              | Dishabilita el sensor para que deje de sensar                                          |

__Interfaz Sensors__

Define el comportamiento de un contenedor de sensores. Dado que una heladera podría disponer de uno o más sensores, un contenedor de sensores facilita el acceso a los mismos. A continuación se describen los metodos de la interfaz:

| Nombre del método | Propósito                                                                    |
|-------------------|------------------------------------------------------------------------------|
| addSensor(sensor) | Agrega el sensor _sensor_ al contenedor                                      |
| hasSensors()      | Permite consultar si el contenedor contiene algún sensor                     |
| size()            | Permite consultar la cantidad de sensores que aloja el contenedor            |
| capacity()        | Permite consultar la cantidad de sensores que el contenedor puede alojar     |
| hasCapacity()     | Permite consultar si el contenedor dispone de capacidad para alojar sensores |
