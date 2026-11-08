El sistema utilizará una arquitectura organizada por capas, separando la interfaz de usuario, la lógica de negocio y el almacenamiento de información.
El objetivo es evitar que las operaciones principales dependan directamente de la interfaz utilizada.

## Capa de presentación

Será la encargada de permitir la interacción entre los usuarios y el sistema.
Contará con dos interfaces:

### Interfaz de consola:

Permitirá realizar las operaciones mediante menús de texto y entradas por teclado.

### Interfaz gráfica:

Se desarrollará utilizando Java Swing y permitirá realizar las mismas operaciones mediante ventanas, botones, formularios y tablas.
Ambas interfaces utilizarán los mismos servicios de negocio.

## Capa de lógica de negocio

Contendrá las reglas y operaciones principales del sistema.
Será responsable de gestionar:

- Productos y categorías.
- Personalización de productos.
- Creación de combos.
- Registro y modificación de pedidos.
- Cambios de estado.
- Aplicación de promociones.
- Cálculo de precios.
- Registro de ventas.
- Cierre de caja.

En esta capa estarán implementados los patrones de diseño seleccionados.

## Capa de persistencia

Será responsable de almacenar y recuperar la información del sistema.
Se encargará de gestionar los datos correspondientes a productos, pedidos, promociones y ventas.
Se utilizarán repositorios para separar las operaciones de almacenamiento de las reglas del negocio.

## Representación de la arquitectura

El funcionamiento general estará organizado de la siguiente manera:

Interfaz de consola / Interfaz gráfica Swing
↓
Capa de aplicación y servicios
↓
Capa de lógica de negocio y patrones de diseño
↓
Capa de persistencia y almacenamiento

De esta manera, las dos interfaces podrán utilizar las mismas operaciones sin duplicar la lógica de negocio.
