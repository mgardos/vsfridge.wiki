# Heladera Inteligente Virtual

## Casos de prueba

### Tomar un alimento del interior de la heladera

Este caso de prueba valida el caso de uso Tomar Producto (CU_TP) y consiste en abrir la puerta de la heladera virtual, seleccionar la imagen de un alimento a retirar del interior y, luego de cerrar la puerta de la heladera, recibir la notificacion en la puerta de la heladera con la informacion de los alimentos en el interior.

### Descripcion

1. Abrir puerta de la heladera virtual
2. Validar que la heladera virtual contiene dos alimentos en su interior
3. Seleccionar la imagen del alimento que se retira
4. Cerrar puerta de la heladera virtual
5. Recibir notificacion en puerta del alimento que permanece en el interior

## Criterio de aceptacion

- La heladera presenta notificacion en puerta
- La notificacion indica el alimento en el interior

### Ejemplos

| Nombre de la imagen del alimento que se retira | Nombre de la imagen del alimento que permanece |
| ---------------------------------------------- | ---------------------------------------------- |
| Manzana                                        | Manteca                                        |
| Manteca                                        | Leche                                          |
| Leche                                          | Carne                                          |
| Carne                                          | Lechuga                                        |
| Lechuga                                        | Manzana                                        |
