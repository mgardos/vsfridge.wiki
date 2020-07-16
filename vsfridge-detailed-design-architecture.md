# Heladera inteligente virtual

## Diseño detallado

### Arquitectura

El siguiente diagrama de componentes presenta las unidades de software que conforman la heladera inteligente virtual:

![diagrama de componentes](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/mgardos/vsfridge/master/src/site/resources/design/components_diagram.puml)

A continuación se describe cada uno de los componentes del diagrama:

#### Modulo Core

Este modulo define las interfaces correspondientes al comportamiento de cada componente de la heladera como de la heladera como unidad. En este modulo también se alojan implementaciones de dichas interfaces que proveen la funcionalidad indispensable para componer un modelo de heladera completamente funcional. Dichas implementaciones conforman una base de codigo sobre la cual construir implementaciones enriquecidas, mas sofisticadas.

#### Modulo Ai

Este modulo aloja la implementacion del modelo basado en deep learning que identifica los alimentos ingresados en el interior de la heladera. Dicha implementacion utiliza transfer learning para aprovechar y extender otro modelo de identificacion de objetos ya conocido y ampliamente entrenado.

#### Modulo Emu

Este modulo implementa el acceso a la heladera virtual mediante protocolo HTTP, exponiendo la funcionalidad y recursos de la heladera inteligente mediante endpoints consumibles por navegadores o clientes web. Cualquier otro protocolo o medio de acceso a la heladera debe ser ubicado en este modulo. 

#### Modulo Assembly

Este modulo define la coordinacion entre diversos componentes para lograr la creación y puesta en marcha de la heladera: creacion y emsamble de las partes de la heladera, disposicion del modelo de identificacion de alimentos, disposicion de imagenes y modelos 3D para la composiciones de escenas correspondientes al interior de la heladera, atención a peticiones de los componentes de emulación que exponen la funcionalidad de la heladera. 

#### Modulo Graphics

Este modulo contiene la carga y generaciones de imagenes y modelos 3D correspondientes a alimentos, interior de la heladera virtual y composiciones de escenas con estos.

#### Modulo Satellite

Este modelo implementa proxies e interfaces de usuario para facilitar el acceso a la heladera virtual: el componente web brinda acceso a la heladera mediante una aplicacion web, mientras que el componente mobile implemente al acceso a la heladera mediante una aplicacion ejecutable en dispositivos mobiles.