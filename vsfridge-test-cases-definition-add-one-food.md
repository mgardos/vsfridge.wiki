# Heladera Inteligente Virtual

## Casos de prueba

### Introducir un alimento en el interior de la heladera

Este caso valida el caso de uso Poner Producto (CU_PP) y consiste en abrir la puerta de la heladera virtual, agregar la imagen de un alimento y, luego de cerrar la puerta de la heladera, recibir la notificacion en la puerta de la heladera con la informacion del producto agregado.

### Descripcion

1. Abrir puerta de la heladera virtual
2. Validar que la heladera virtual no contiene alimentos en su interior
3. Agregar la imagen del alimento
4. Cerrar puerta de la heladera virtual
5. Recibir notificacion en puerta de alimento detectado

### Criterio de aceptacion

- La heladera presenta notificacion en puerta
- La notificacion indica que un alimento fue agregado y datos del alimento

### Ejemplos

| Nombre de la imagen del alimento |
| -------------------------------- |
| Manzana                          |
| Manteca                          |
| Leche                            |
| Carne                            |
| Lechuga                          |
