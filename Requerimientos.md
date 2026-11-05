REQUISITOS FUNCIONALES
Código | Descripción | Usuario funcional
-- | -- | --
RF01 | El sistema deberá permitir registrar productos en el menú de la cafetería, indicando nombre, descripción, categoría y precio. | Administrador
RF02 | El sistema deberá permitir modificar y eliminar productos existentes. | Administrador
RF03 | El sistema deberá permitir organizar los productos en diferentes categorías, como bebidas y alimentos. | Administrador
RF04 | El sistema deberá permitir agregar complementos y adiciones a los productos seleccionados. | Mesero
RF05 | El sistema deberá actualizar el precio y la descripción de un producto cuando se agreguen complementos. | Sistema
RF06 | El sistema deberá permitir crear combos mediante la selección de diferentes productos y opciones disponibles. | Administrador
RF07 | El sistema deberá calcular el precio total de los combos según los productos seleccionados. | Sistema
RF08 | El sistema deberá permitir registrar pedidos con los productos y cantidades solicitados por el cliente. | Mesero
RF09 | El sistema deberá permitir modificar el contenido de un pedido antes de finalizar su preparación. | Mesero
RF10 | El sistema deberá permitir actualizar el estado de los pedidos durante las diferentes etapas de atención. | Cocina
RF11 | El sistema deberá generar notificaciones internas a cocina, caja y mesero cuando cambie el estado de un pedido. | Sistema
RF12 | El sistema deberá permitir configurar promociones aplicables según determinados horarios o días de la semana. | Administrador
RF13 | El sistema deberá verificar las condiciones de las promociones y aplicarlas cuando correspondan. | Sistema
RF14 | El sistema deberá calcular el valor final de los pedidos teniendo en cuenta productos, complementos, combos y promociones. | Sistema
RF15 | El sistema deberá registrar las ventas realizadas para permitir su posterior consulta. | Cajero
RF16 | El sistema deberá permitir realizar el cierre de caja con base en las ventas registradas. | Cajero
RF17 | El sistema deberá generar reportes de ventas con información de las operaciones realizadas. | Administrador

REQUISITOS NO FUNCIONALES
Código | Descripción
-- | --
RNF01 | El sistema deberá desarrollarse utilizando el lenguaje de programación Java.
RNF02 | La aplicación deberá contar con una versión ejecutable por consola y una interfaz gráfica sencilla.
RNF03 | Ambas interfaces deberán utilizar el mismo núcleo de lógica de negocio.
RNF04 | El código fuente deberá organizarse en clases y paquetes con responsabilidades claramente definidas.
RNF05 | El sistema deberá aplicar principios SOLID para facilitar el mantenimiento y la ampliación del código.
RNF06 | La aplicación deberá implementar patrones de diseño que permitan incorporar nuevas funcionalidades sin modificar innecesariamente los componentes existentes.
RNF07 | El sistema deberá validar los datos ingresados para evitar registros incompletos, precios inválidos o cantidades incorrectas.
RNF08 | La interfaz deberá presentar la información de productos, pedidos y ventas de manera clara y comprensible.
RNF09 | El sistema deberá mantener la consistencia de los precios y totales durante la creación y modificación de pedidos.
RNF10 | Las notificaciones internas deberán reflejar correctamente los cambios de estado de los pedidos.
RNF11 | El proyecto deberá contar con pruebas unitarias para verificar el funcionamiento de las clases y los patrones de diseño implementados.
RNF12 | El código fuente deberá almacenarse en un repositorio Git con historial de cambios y aportes de los integrantes.

