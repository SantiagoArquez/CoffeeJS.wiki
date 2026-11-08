Durante el análisis del sistema se identificaron diferentes situaciones que podrían generar problemas de mantenimiento, reutilización y ampliación si se desarrollaran mediante una estructura de programación tradicional.

Se seleccionaron cuatro situaciones principales que justifican la aplicación de patrones de diseño.

## Personalización de productos
### Problema identificado:

Los productos de la cafetería pueden tener diferentes ingredientes, complementos y adiciones que modifican su precio y descripción.
Por ejemplo, un café puede incluir leche adicional, crema o jarabe, mientras que un sándwich puede incluir queso extra, tocineta o vegetales adicionales.
Una solución poco flexible consistiría en crear una clase diferente para cada combinación posible de ingredientes. Esto provocaría un crecimiento innecesario de clases y dificultaría agregar nuevas opciones de personalización.

### Patrón seleccionado: Decorator (Estructural).
El patrón Decorator permite agregar características y comportamientos a un objeto mediante objetos que lo envuelven, sin necesidad de modificar directamente su clase original.
En este sistema, cada complemento funcionará como un decorador que agregará su propio valor al precio y modificará la descripción del producto.

### Ejemplo de aplicación:

Un cliente selecciona un café básico de $4.000 y agrega crema por $1.000 y jarabe por $1.500.
El resultado será un producto personalizado cuyo valor total será de $6.500.

### Clases propuestas:

- Producto: componente base.
- ProductoBase: implementación concreta del producto.
- DecoradorProducto: clase abstracta para los complementos.
- AdicionCrema: decorador de crema.
- AdicionJarabe: decorador de jarabe.
- AdicionLeche: decorador de leche adicional.}

### Alternativa considerada:

Crear subclases para cada combinación de productos y complementos.

### Razón para descartarla:

Esta alternativa generaría una cantidad excesiva de clases y dificultaría la incorporación de nuevos ingredientes o combinaciones.

### Consecuencias del patrón:

Como ventaja, permite agregar complementos de forma flexible y combinar diferentes opciones sin modificar los productos originales.
Como desventaja, aumenta la cantidad de objetos y puede hacer que la estructura interna sea más compleja de comprender y depurar.

### Relación con SOLID:

Se relaciona principalmente con el principio Open/Closed, porque permite extender las funcionalidades de un producto sin modificar su implementación original. También favorece el Single Responsibility Principle, debido a que cada decorador tiene una responsabilidad específica.

##  Creación de combos

### Problema identificado:

La cafetería necesita ofrecer combos que pueden estar compuestos por diferentes productos y opciones.
Por ejemplo, un combo puede incluir una hamburguesa, una bebida y unas papas. Otro puede incluir un café, un sándwich y un postre.
Si la creación de estos combos se realiza mediante constructores con muchos parámetros o mediante condicionales dentro del menú principal, el proceso puede volverse difícil de mantener y ampliar.

### Patrón seleccionado: Builder (Creacional).

El patrón Builder permite construir objetos complejos paso a paso, separando el proceso de construcción de la representación final del objeto.
En el sistema, permitirá crear combos mediante la selección progresiva de productos, complementos y cantidades.

### Ejemplo de aplicación:

Para crear un combo, el administrador podrá seleccionar:

1. Un producto principal.
2. Una bebida.
3. Un acompañamiento.
4. Los complementos adicionales.

Al finalizar, el sistema construirá el combo y calculará su precio total.

### Clases propuestas:

- Combo: producto final construido.
- ComboBuilder: interfaz que define los pasos de construcción.
- ComboPersonalizadoBuilder: implementación de la construcción del combo.
- DirectorCombo: encargado de coordinar el proceso de construcción.

###  Alternativa considerada:

Utilizar un constructor tradicional con todos los parámetros necesarios para crear un combo.

### Razón para descartarla:

A medida que se agreguen nuevas opciones, el constructor podría tener demasiados parámetros, lo que dificultaría su utilización y mantenimiento.

### Consecuencias del patrón:

Como ventaja, permite construir combos de manera organizada y facilita agregar nuevas opciones sin modificar el proceso completo.
Como desventaja, requiere crear clases adicionales y puede resultar innecesario para objetos con pocos atributos.

### Relación con SOLID:

Se relaciona con el Single Responsibility Principle, porque separa la construcción del combo de su representación final. También favorece el Open/Closed Principle al facilitar la incorporación de nuevas formas de construir combos.

## Notificaciones cuando cambia el estado de un pedido

### Problema identificado:

Los pedidos pasan por diferentes estados durante el proceso de atención, como pendiente, en preparación, listo y entregado.
Cuando se modifica el estado de un pedido, las áreas de cocina, caja y mesero necesitan recibir una notificación para mantenerse informadas.
Una implementación poco flexible consistiría en llamar directamente a cada módulo desde la clase encargada de gestionar los pedidos.
Esto generaría un acoplamiento entre las diferentes áreas y dificultaría agregar nuevos destinatarios de las notificaciones.

### Patrón seleccionado: Observer (Comportamiento).

El patrón Observer establece una relación de suscripción entre un objeto que genera cambios y otros objetos interesados en recibir información sobre esos cambios.
En el sistema, el pedido será el objeto que notifica a los diferentes observadores cuando se modifica su estado.

### Ejemplo de aplicación:

Cuando cocina cambia el estado de un pedido de "En preparación" a "Listo", el sistema notificará automáticamente a los módulos de caja y mesero.

### Clases propuestas:

- ObservablePedido: interfaz del objeto que genera notificaciones.
- Pedido: objeto que mantiene el estado y administra los observadores.
- ObservadorPedido: interfaz para los destinatarios.
- NotificacionCocina: observador del área de cocina.
- NotificacionCaja: observador del área de caja.
- NotificacionMesero: observador del área de meseros.

### Alternativa considerada:

Realizar llamadas directas desde la clase Pedido hacia cada uno de los módulos que necesitan recibir notificaciones.

### Razón para descartarla:

Esta alternativa generaría dependencias directas entre los módulos y obligaría a modificar la clase Pedido cada vez que se agregue un nuevo destinatario.

### Consecuencias del patrón:

Como ventaja, permite incorporar nuevos observadores sin modificar la lógica principal del pedido y facilita la comunicación entre los módulos.
Como desventaja, puede generar una cantidad considerable de notificaciones si no se administra correctamente la suscripción de los observadores.

### Relación con SOLID:

Se relaciona con el Open/Closed Principle, porque permite agregar nuevos observadores sin modificar la estructura principal. También favorece el Dependency Inversion Principle mediante la comunicación a través de interfaces.

##  Aplicación de promociones

### Problema identificado:

La cafetería necesita manejar diferentes promociones que pueden variar según el día, el horario o las condiciones de compra.
Por ejemplo:

- Descuento del 10 % en bebidas durante determinados horarios.
- Promoción de combos los fines de semana.
- Descuento especial en determinados productos.

Una solución poco flexible sería implementar todas las condiciones dentro de una única clase mediante múltiples estructuras condicionales.
Esto provocaría que la clase encargada de calcular los precios creciera cada vez que se agregue una nueva promoción.

### Patrón seleccionado: Strategy (Comportamiento).

El patrón Strategy permite definir diferentes algoritmos dentro de clases independientes y utilizarlos de manera intercambiable.
En el sistema, cada promoción tendrá su propia estrategia de aplicación y cálculo del descuento.

### Ejemplo de aplicación:

Cuando un cliente realiza un pedido, el sistema verifica las promociones disponibles y selecciona aquellas cuyas condiciones se cumplen.
Cada estrategia calcula el descuento correspondiente y permite obtener el valor final del pedido.

### Clases propuestas:

- EstrategiaPromocion: interfaz que define el comportamiento de una promoción.
- PromocionPorHorario: estrategia de promoción por horario.
- PromocionPorDia: estrategia de promoción por día.
- PromocionPorProducto: estrategia de promoción por producto.
- CalculadoraPromociones: clase encargada de utilizar las estrategias disponibles.

### Alternativa considerada:

Implementar todas las promociones mediante condicionales dentro de una sola clase.

### Razón para descartarla:

Esto generaría una clase difícil de mantener, debido a que cada nueva promoción requeriría modificar las condiciones existentes.

### Consecuencias del patrón:

Como ventaja, permite incorporar nuevas promociones de manera independiente y facilita modificar las reglas comerciales de la cafetería.
Como desventaja, requiere crear diferentes clases para cada estrategia, lo que puede aumentar la cantidad de componentes del sistema.

### Relación con SOLID:

Se relaciona con el Open/Closed Principle, porque permite incorporar nuevas estrategias sin modificar las existentes. También aplica el Dependency Inversion Principle al depender de una abstracción y no de implementaciones concretas.