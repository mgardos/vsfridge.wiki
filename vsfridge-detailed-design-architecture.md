# Heladera inteligente virtual

## Diseño detallado

### Arquitectura

El siguiente diagrama de componentes presenta las unidades de software que conforman la heladera inteligente virtual:

![diagrama de componentes](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/mgardos/vsfridge/master/src/site/resources/design/components_diagram.puml)

A continuación se describe cada uno de los componentes del diagrama:

#### Modulo Core

En este modulo de definen las interfaces que definen el comportamiento de cada componente de la heladera como de la heladera como unidad. En este modulo también se alojan implementaciones de dichas interfaces que proveen la funcionalidad indispensable para componer un modelo de heladera completamente funcional. Dichas implementaciones conforman una base de codigo sobre la cual construir implementaciones enriquecidas, mas sofisticadas.

Los paquetes definidos en este modulo son los siguientes:

+ Parts

...

+ Assembler

...

+ Labeler

...

+ Inspector

...

#### Modulo Ai

...

#### Modulo Emu

...

#### Modulo Assembly

...

#### Modulo Graphics

...

#### Modulo Satellite

...