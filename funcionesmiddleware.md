User: mira todas las funciones de los middlewares adjuntados para cada componente. ahora haz una lista de 5 funciones resueltas que puedan preguntar en otro modelo de examen, ya sea exendiendo el middleware de un componente ya existente o añadiendo un middleware para un componente nuevo

GitHub Copilot: He analizado los middlewares adjuntos. En ellos se evalúan principalmente:
1. **Propiedad (Ownership)**: Si el usuario es dueño del restaurante/producto/pedido/review (`checkRestaurantOwnership`, `checkProductOwnership`, `checkReviewOwnership`).
2. **Restricciones de estado y dependencias**: Evitar borrar algo si tiene dependencias (`restaurantHasNoOrders`, `checkProductHasNotBeenOrdered`) o transiciones de estado válidas en pedidos (`checkOrderIsPending`, `checkOrderCanBeSent`).
3. **Reglas de negocio**: Solo valorar si has pedido (`userHasPlacedOrderInRestaurant`), no valorar dos veces (`checkCustomerHasNotReviewed`).

Basado en estos patrones, aquí tienes **5 propuestas de middlewares resueltos** que son típicos de exámenes, ya sea extendiendo los componentes actuales o simulando nuevas funcionalidades lógicas:

### 1. Verificar que un pedido solo se puede valorar si ya ha sido entregado (Componente: `ReviewMiddleware`)
*Contexto:* En los exámenes es muy común pedir que una acción solo se pueda realizar si otra entidad está en un estado concreto. Un cliente no debería poder valorar un restaurante si su pedido aún está en reparto o pendiente.

```javascript
import { Order } from '../models/models.js'

const checkOrderIsDeliveredForReview = async (req, res, next) => {
  try {
    // Buscamos si existe al menos un pedido del usuario en ese restaurante que ya esté entregado
    const deliveredOrders = await Order.count({
      where: { 
        restaurantId: req.params.restaurantId,
        userId: req.user.id,
        // Asumiendo que 'deliveredAt' es un campo de fecha que indica entrega (como se ve en OrderMiddleware)
        deliveredAt: {
          [Op.ne]: null 
        }
      }
    })
    
    if (deliveredOrders > 0) {
      return next()
    }
    return res.status(409).send('You can only review a restaurant after receiving a delivered order.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 2. Verificar que los productos de un pedido pertenecen al restaurante del pedido (Componente: `OrderMiddleware`)
*Contexto:* Al crear un pedido (con un `restaurantId` y un array de `products`), hay que evitar que un usuario malicioso inserte el ID de un producto de un *McDonalds* en un pedido de un *KFC*.

```javascript
import { Product } from '../models/models.js'

const checkProductsBelongToSameRestaurant = async (req, res, next) => {
  try {
    const { restaurantId, products } = req.body // products suele ser un array de IDs o [{productId, quantity}]
    
    // Extraemos solo los IDs de los productos
    const productIds = products.map(p => p.productId)
    
    const validProductsCount = await Product.count({
      where: {
        id: productIds,
        restaurantId: restaurantId
      }
    })

    // Si la cantidad de productos válidos coincide con la longitud del array enviado, todos son de ese restaurante
    if (validProductsCount === productIds.length) {
      return next()
    }
    return res.status(409).send('One or more products do not belong to the selected restaurant.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 3. Evitar borrar o desactivar un restaurante si tiene pedidos en curso (Componente: `RestaurantMiddleware`)
*Contexto:* El middleware actual `restaurantHasNoOrders` prohíbe acciones si hay *algún* pedido en el historial. Otro enfoque de examen es permitir la acción *solo si* no hay pedidos "activos" o "pendientes", sin importar el histórico.

```javascript
import { Order } from '../models/models.js'
import { Op } from 'sequelize'

const checkRestaurantHasNoActiveOrders = async (req, res, next) => {
  try {
    // Un pedido está activo si no ha sido entregado (deliveredAt es nulo)
    const activeOrdersCount = await Order.count({
      where: { 
        restaurantId: req.params.restaurantId,
        deliveredAt: null // Falta entregar
      }
    })
    
    if (activeOrdersCount === 0) {
      return next()
    }
    return res.status(409).send('Cannot perform this action because the restaurant has active orders pending delivery.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 4. Verificar que un producto está disponible/en stock antes de añadirlo (Componente: `ProductMiddleware`)
*Contexto:* Ideal para cuando extienden el modelo `Product` añadiéndole un campo `availability` (booleano) o `stock` (entero). Si el cliente intenta pedir algo agotado, debemos pararlo.

```javascript
import { Product } from '../models/models.js'

const checkProductIsAvailable = async (req, res, next) => {
  try {
    const product = await Product.findByPk(req.params.productId)
    
    if (!product) {
      return res.status(404).send('Product not found')
    }
    
    // Supongamos que añadieron un campo booleano 'availability' en el examen
    if (product.availability) {
      return next()
    }
    return res.status(409).send('This product is currently out of stock or unavailable.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 5. Verificar límite máximo de productos por pedido (Componente: `OrderMiddleware`)
*Contexto:* Típica restricción de negocio para evitar saturar el sistema o envíos irreales (ej. un usuario pide 500 hamburguesas en un mismo pedido para crashear el backend).

```javascript
const checkOrderMaximumProductsLimit = async (req, res, next) => {
  try {
    const { products } = req.body // Asumimos [{productId: 1, quantity: 2}, ...]
    
    const MAXIMUM_PRODUCTS_PER_ORDER = 20
    
    // Sumamos todas las cantidades de los productos en el pedido
    const totalQuantity = products.reduce((acc, currentProduct) => acc + currentProduct.quantity, 0)
    
    if (totalQuantity <= MAXIMUM_PRODUCTS_PER_ORDER) {
      return next()
    }
    
    return res.status(409).send(`You cannot order more than ${MAXIMUM_PRODUCTS_PER_ORDER} items in a single order.`)
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

User: haz 5 mas

GitHub Copilot: Aquí tienes **5 nuevas propuestas de middlewares resueltos** con escenarios muy comunes en exámenes, tocando lógica de negocio adicional y restricciones de integridad:

### 1. Evitar borrar una categoría si todavía tiene productos asociados (Nuevo componente: `ProductCategoryMiddleware`)
*Contexto:* Un clásico de exámenes de Sequelize. Antes de borrar una entidad "padre" (una categoría de productos), debes comprobar que no haya entidades "hijas" (productos) usándola, para evitar o gestionar huérfanos antes del borrado.

```javascript
import { Product } from '../models/models.js'

const checkCategoryHasNoProducts = async (req, res, next) => {
  try {
    const productsCount = await Product.count({
      where: { productCategoryId: req.params.productCategoryId }
    })
    
    if (productsCount === 0) {
      return next()
    }
    return res.status(409).send('Cannot delete category: there are still products assigned to it.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}

export { checkCategoryHasNoProducts }
```

### 2. Verificar límite de pedidos en curso por cliente (Componente: `OrderMiddleware`)
*Contexto:* Para evitar spam o colapso, se puede establecer una restricción donde un cliente (`customer`) no puede tener más de N pedidos "abiertos" (pendientes, en cocina o en reparto) de forma simultánea.

```javascript
import { Order } from '../models/models.js'
import { Op } from 'sequelize'

const checkUserPendingOrdersLimit = async (req, res, next) => {
  try {
    const MAX_PENDING_ORDERS = 3

    // Contamos pedidos del usuario que aún no han sido entregados
    const pendingOrdersCount = await Order.count({
      where: {
        userId: req.user.id,
        deliveredAt: null // Si es null, el pedido aún está en curso
      }
    })
    
    if (pendingOrdersCount < MAX_PENDING_ORDERS) {
      return next()
    }
    return res.status(409).send(`You reach the limit of ${MAX_PENDING_ORDERS} active orders. Please wait until they are delivered.`)
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 3. Verificar que un Restaurante está activo/abierto antes de pedir (Componente: `OrderMiddleware`)
*Contexto:* Imaginemos que en el examen añaden un campo `status` o `isOpen` al modelo `Restaurant`. Al intentar crear un nuevo pedido, el middleware debe frenar la petición si el restaurante está cerrado.

```javascript
import { Restaurant } from '../models/models.js'

const checkRestaurantIsOpen = async (req, res, next) => {
  try {
    // Si viene en el body al crear el pedido
    const restaurantId = req.body.restaurantId 
    
    const restaurant = await Restaurant.findByPk(restaurantId)
    if (!restaurant) {
      return res.status(404).send('Restaurant not found')
    }

    // Suponiendo que el modelo Restaurant tiene un campo booleano 'isOpen' o 'status === active'
    if (restaurant.status === 'online') { 
      return next()
    }
    return res.status(409).send('This restaurant is currently closed or offline.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 4. Límite de "Productos Destacados" por restaurante (Componente: `ProductMiddleware`)
*Contexto:* Un examen puede pedir que añadas un booleano `isPromoted` a los productos, con la regla de negocio de que un restaurante **solo puede tener 5 productos promocionados al mismo tiempo**. Se aplicaría al crear o editar el producto.

```javascript
import { Product } from '../models/models.js'

const checkPromotedProductsLimit = async (req, res, next) => {
  try {
    // Si la petición no intenta destacar el producto, dejamos pasar
    if (!req.body.isPromoted) {
      return next()
    }

    const MAX_PROMOTED = 5
    // En body o param dependiendo de si es crear o actualizar
    const restaurantId = req.body.restaurantId || req.params.restaurantId 

    const promotedCount = await Product.count({
      where: {
        restaurantId: restaurantId,
        isPromoted: true
      }
    })

    if (promotedCount < MAX_PROMOTED) {
      return next()
    }
    return res.status(409).send(`A restaurant can only have up to ${MAX_PROMOTED} promoted products.`)
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 5. Evitar que el dueño responda dos veces a la misma reseña (Componente: `ReviewMiddleware`)
*Contexto:* Supón que los dueños pueden responder (`reply`) a una `Review` específica. El examen te pide asegurar que no se pueda responder o editar la respuesta si ya existe una.

```javascript
import { Review } from '../models/models.js'

const checkReviewNotAlreadyReplied = async (req, res, next) => {
  try {
    const review = await Review.findByPk(req.params.reviewId)
    
    if (!review) {
      return res.status(404).send('Review not found')
    }

    // Suponiendo que hay un campo 'ownerReply' o similar en el modelo Review
    if (review.ownerReply === null || review.ownerReply === '') {
      return next()
    }
    
    return res.status(409).send('You have already replied to this review. Modifications are not allowed.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

User: haz 5 mas

GitHub Copilot: Aquí tienes **5 propuestas adicionales** de middlewares resueltos, enfocados en reglas de negocio avanzadas, fechas y dependencias (temas que encantan en los exámenes prácticos para comprobar el manejo de Sequelize y la lógica condicional):

### 1. Tiempo límite para poder valorar un pedido entregado (Componente: `ReviewMiddleware`)
*Contexto:* En muchos sitios reales (y en exámenes), no puedes valorar un restaurante por un pedido que hiciste hace 3 años. El examen podría pedir: "Solo se puede poner una reseña si el último pedido entregado fue hace menos de 7 días".

```javascript
import { Order } from '../models/models.js'
import { Op } from 'sequelize'

const checkReviewTimeLimit = async (req, res, next) => {
  try {
    const SEVEN_DAYS_MS = 7 * 24 * 60 * 60 * 1000

    // Buscamos el pedido entregado más reciente del usuario en ese restaurante
    const lastOrder = await Order.findOne({
      where: { 
        restaurantId: req.params.restaurantId,
        userId: req.user.id,
        deliveredAt: { [Op.not]: null }
      },
      order: [['deliveredAt', 'DESC']]
    })

    if (!lastOrder) {
      return res.status(409).send('No delivered orders found to review.')
    }

    // Comprobamos si no han pasado más de 7 días desde la entrega
    const timeSinceDelivery = new Date() - new Date(lastOrder.deliveredAt)
    if (timeSinceDelivery <= SEVEN_DAYS_MS) {
      return next()
    }
    
    return res.status(409).send('The 7-day window to leave a review has expired.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 2. Validar importe mínimo del pedido exigido por el restaurante (Componente: `OrderMiddleware`)
*Contexto:* Si al modelo `Restaurant` le añadiesen en el examen un atributo `minimumOrderAmount` (ej. Pedido Mínimo: 15€), tendrías que comprobar al crear un pedido que el coste total de los productos solicitados supera esa cifra.

```javascript
import { Restaurant, Product } from '../models/models.js'

const checkMinimumOrderAmount = async (req, res, next) => {
  try {
    const { restaurantId, products } = req.body // products: [{productId, quantity}, ...]
    
    const restaurant = await Restaurant.findByPk(restaurantId)
    
    // Si el restaurante no impone un mínimo, dejamos pasar
    if (!restaurant.minimumOrderAmount) {
      return next()
    }

    // Calculamos el coste total del pedido
    let totalCost = 0
    for (const item of products) {
      const dbProduct = await Product.findByPk(item.productId)
      totalCost += dbProduct.price * item.quantity
    }

    if (totalCost >= restaurant.minimumOrderAmount) {
      return next()
    }
    return res.status(409).send(`Your order must reach the minimum amount of ${restaurant.minimumOrderAmount}€`)
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 3. Evitar el colapso de cocina: Límite de pedidos activos por restaurante (Componente: `OrderMiddleware`)
*Contexto:* Un control de saturación. El examen pide que si un restaurante tiene más de "N" pedidos pendientes de preparar o entregar (activos), automáticamente rechace nuevos pedidos temporalmente. 

```javascript
import { Order } from '../models/models.js'

const checkRestaurantCapacity = async (req, res, next) => {
  try {
    const MAX_ACTIVE_ORDERS = 30 // Imaginemos que este límite lo especifican en el enunciado

    // Contamos pedidos que no han sido entregados (pendientes, en preparación o enviados)
    const activeOrdersCount = await Order.count({
      where: {
        restaurantId: req.body.restaurantId,
        deliveredAt: null 
      }
    })

    if (activeOrdersCount < MAX_ACTIVE_ORDERS) {
      return next()
    }
    
    return res.status(409).send('The restaurant is currently running at maximum capacity. Cannot accept more orders right now.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 4. Tiempo límite para editar reseñas (Componente: `ReviewMiddleware`)
*Contexto:* Te piden validar que los clientes puedan modificar el texto o puntuación de su reseña, pero *solo* durante las primeras 24 horas tras haberla publicado, usando el campo `createdAt` que Sequelize genera por defecto.

```javascript
import { Review } from '../models/models.js'

const checkReviewEditableTimeframe = async (req, res, next) => {
  try {
    const review = await Review.findByPk(req.params.reviewId)
    
    if (!review) {
      return res.status(404).send('Review not found')
    }

    const TWENTY_FOUR_HOURS_MS = 24 * 60 * 60 * 1000
    const timeSinceCreation = new Date() - new Date(review.createdAt)

    if (timeSinceCreation <= TWENTY_FOUR_HOURS_MS) {
      return next()
    }
    
    return res.status(409).send('Reviews can only be edited within the first 24 hours of creation.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 5. Evitar borrar "Categorías de Restaurante" en uso (Componente: `RestaurantCategoryMiddleware`)
*Contexto:* Del mismo modo que no se borran categorías de productos en uso, es muy habitual pedir que administres las `RestaurantCategories` (ej: "Italiano", "Comida Rápida") y evites que un Admin borre una categoría si todavía existen restaurantes asociados a la misma.

```javascript
import { Restaurant } from '../models/models.js'

const checkRestaurantCategoryHasNoRestaurants = async (req, res, next) => {
  try {
    // Comprobamos si hay restaurantes que pertenezcan a la categoría que se intenta borrar
    const restaurantsCount = await Restaurant.count({
      where: { restaurantCategoryId: req.params.restaurantCategoryId }
    })
    
    if (restaurantsCount === 0) {
      return next() // Categoría vacía, se puede borrar
    }
    
    return res.status(409).send('Cannot delete this category because there are restaurants associated with it. Please reassign them first.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}

export { checkRestaurantCategoryHasNoRestaurants }
```

User: haz 5 mas

GitHub Copilot: ¡Claro! Aquí tienes **5 escenarios más**, muy típicos en exámenes de Node.js/Sequelize, donde las reglas de negocio involucran la protección contra acciones indebidas de los usuarios, límites de negocio y bloqueos de seguridad:

### 1. Evitar que un cliente cancele un pedido que ya está en preparación (Componente: `OrderMiddleware`)
*Contexto:* Un caso de uso fundamental. Un cliente puede arrepentirse y cancelar su pedido, pero **solo si el restaurante no ha empezado a prepararlo**. Si el campo `startedAt` ya tiene fecha, la cancelación debe ser denegada.

```javascript
import { Order } from '../models/models.js'

const checkOrderCanBeCancelled = async (req, res, next) => {
  try {
    const order = await Order.findByPk(req.params.orderId)
    
    if (!order) {
      return res.status(404).send('Order not found')
    }

    // Si startedAt es nulo, significa que sigue pendiente y se puede cancelar
    if (order.startedAt === null) {
      return next()
    }
    
    return res.status(409).send('You cannot cancel an order that is already being prepared or has been sent.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 2. Evitar que el dueño borre un producto que forma parte de un pedido en curso (Componente: `ProductMiddleware`)
*Contexto:* Ya existe un middleware que impide borrar un producto si tiene pedidos históricos (`checkProductHasNotBeenOrdered`). Pero en un examen te podrían pedir una variante más realista: "Se puede borrar el producto de la carta, **salvo que** haya algún pedido activo (no entregado) que lo contenga, para no romper la vista del pedido actual".

```javascript
import { Product, Order } from '../models/models.js'

const checkProductNotInActiveOrders = async (req, res, next) => {
  try {
    const product = await Product.findByPk(req.params.productId, {
      include: {
        model: Order,
        as: 'orders',
        where: {
          deliveredAt: null // Solo nos importan los pedidos no entregados
        },
        required: false // LEFT JOIN para no filtrar el producto si no hay pedidos
      }
    })

    if (!product) {
      return res.status(404).send('Product not found')
    }

    // Si el array de 'orders' está vacío, significa que no hay pedidos activos con este producto
    if (product.orders.length === 0) {
      return next()
    }

    return res.status(409).send('Cannot delete or modify this product because it is part of an active order pending delivery.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 3. Evitar el "auto-bombo": El dueño no puede valorar su propio restaurante (Componente: `ReviewMiddleware`)
*Contexto:* Para evitar puntuaciones infladas artificialmente (fraude), te piden crear un middleware de seguridad que compruebe si el usuario que está intentando publicar la valoración es, en realidad, el propietario creador del restaurante.

```javascript
import { Restaurant } from '../models/models.js'

const checkNotOwnerReviewingOwnRestaurant = async (req, res, next) => {
  try {
    const restaurantId = req.params.restaurantId || req.body.restaurantId
    const restaurant = await Restaurant.findByPk(restaurantId)

    if (!restaurant) {
      return res.status(404).send('Restaurant not found')
    }

    // Si el id del usuario de la petición NO es igual al dueño del restaurante, adelante
    if (req.user.id !== restaurant.userId) {
      return next()
    }

    return res.status(403).send('Action forbidden: Owners are not allowed to review their own restaurants.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}

export { checkNotOwnerReviewingOwnRestaurant }
```

### 4. Límite del plan de suscripción: Máximo de restaurantes por propietario (Componente: `RestaurantMiddleware`)
*Contexto:* Imagina que la plataforma tiene límites de negocio gratuitos. Este es un clásico donde te dicen: "Un usuario tipo 'owner' solo puede tener dados de alta un máximo de 3 restaurantes en su cuenta". Se usaría en la ruta de creación `POST /restaurants`.

```javascript
import { Restaurant } from '../models/models.js'

const checkOwnerMaxRestaurantsLimit = async (req, res, next) => {
  try {
    const MAX_RESTAURANTS_PER_OWNER = 3

    // Contamos cuántos restaurantes tiene registrados el usuario activo
    const restaurantsCount = await Restaurant.count({
      where: { userId: req.user.id }
    })

    if (restaurantsCount < MAX_RESTAURANTS_PER_OWNER) {
      return next()
    }

    return res.status(409).send(`Subscription limit reached. You can only manage up to ${MAX_RESTAURANTS_PER_OWNER} restaurants.`)
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 5. Blindaje de estado final: Impedir modificaciones en pedidos entregados (Componente: `OrderMiddleware`)
*Contexto:* Un estado `entregado` (o cerrado/cancelado) se considera un "estado muerto" en bases de datos. El examen te puede pedir que impidas cualquier edición posterior (añadir productos, cambiar dirección, o retroceder estados) si el pedido ya fue marcado como entregado.

```javascript
import { Order } from '../models/models.js'

const checkOrderIsNotCompleted = async (req, res, next) => {
  try {
    const order = await Order.findByPk(req.params.orderId)

    if (!order) {
      return res.status(404).send('Order not found')
    }

    // Si entregado es nulo, el pedido sigue vivo y se puede modificar (ej. enviándolo o editándolo)
    if (order.deliveredAt === null) {
      return next()
    }

    return res.status(409).send('This order is already marked as delivered and cannot be modified any further.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

User: haz 5 mas

GitHub Copilot: Aquí tienes **5 nuevos escenarios resueltos**, esta vez centrándonos en validaciones de consistencia de datos, estados de aplicación y prevenciones de "casos límite" (edge cases) que los profesores adoran poner en los exámenes:

### 1. Evitar cambiar el precio de un producto si hay pedidos pendientes (Componente: `ProductMiddleware`)
*Contexto:* Un caso de la vida real. Un restaurante quiere subir el precio de un producto, pero hay clientes que lo han pedido hace unos minutos y su pedido aún no ha sido entregado. Modificar el precio ahora podría descuadrar la contabilidad de ese pedido "en vuelo". 

```javascript
import { Product, Order } from '../models/models.js'

const checkProductPriceCannotChangeIfPendingOrders = async (req, res, next) => {
  try {
    const product = await Product.findByPk(req.params.productId, {
      include: {
        model: Order,
        as: 'orders',
        where: { deliveredAt: null }, // Pedidos pendientes de entregar
        required: false
      }
    })

    // Si la petición no intenta cambiar el precio, lo dejamos pasar
    if (!req.body.price || Number(req.body.price) === Number(product.price)) {
      return next()
    }

    // Si intenta cambiar el precio y hay pedidos activos vinculados al producto:
    if (product.orders && product.orders.length > 0) {
      return res.status(409).send('Cannot update product price while it is included in active, undelivered orders.')
    }

    return next()
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 2. Impedir que un cliente edite o borre su reseña si el dueño ya contestó (Componente: `ReviewMiddleware`)
*Contexto:* Para evitar que un cliente cambie su queja después de que el dueño haya pedido disculpas, obligando a mantener la integridad de la conversación.

```javascript
import { Review } from '../models/models.js'

const checkReviewCannotBeModifiedIfReplied = async (req, res, next) => {
  try {
    const review = await Review.findByPk(req.params.reviewId)
    
    if (!review) {
      return res.status(404).send('Review not found')
    }

    // Si el dueño ya ha introducido una respuesta (asumiendo que 'ownerReply' guarda ese texto)
    if (review.ownerReply !== null && review.ownerReply.trim() !== '') {
      return res.status(409).send('You cannot edit or delete a review once the restaurant owner has replied to it.')
    }
    
    return next()
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 3. Exigir que un restaurante tenga carta antes de poder abrir/publicarse (Componente: `RestaurantMiddleware`)
*Contexto:* Imagina que los restaurantes tienen un estado (por ejemplo un atributo `status`). Un usuario "Owner" crea su restaurante, pero se olvida de añadir productos. Si lo pusiera visible, la app petaría o quedaría feo. El middleware evita que pueda "abrirlo" si está vacío.

```javascript
import { Restaurant, Product } from '../models/models.js'

const checkRestaurantHasProductsToOpen = async (req, res, next) => {
  try {
    // Si la petición no busca poner el restaurante en estado "online", pasa al siguiente
    if (req.body.status !== 'online') {
      return next()
    }

    // Si intenta ponerlo online, comprobamos cuántos productos tiene
    const productsCount = await Product.count({
      where: { restaurantId: req.params.restaurantId }
    })

    if (productsCount > 0) {
      return next()
    }

    return res.status(409).send('A restaurant cannot be set to online without having at least one product in its menu.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 4. Límite máximo de pedidos diarios por usuario (Anti-Spam) (Componente: `OrderMiddleware`)
*Contexto:* Evitar que un bot o un usuario malicioso haga cientos de pedidos pequeños en un solo día, saturando la base de datos o a los restaurantes en la plataforma. Hay que calcular usando variables de fecha de JavaScript u operadores de la base de datos.

```javascript
import { Order } from '../models/models.js'
import { Op } from 'sequelize'

const checkDailyOrderLimit = async (req, res, next) => {
  try {
    const MAX_DAILY_ORDERS = 5
    
    // Conseguimos la fecha/hora de hoy a las 00:00:00
    const startOfToday = new Date()
    startOfToday.setHours(0, 0, 0, 0)

    const todaysOrdersCount = await Order.count({
      where: {
        userId: req.user.id,
        createdAt: {
          [Op.gte]: startOfToday // Creados desde el inicio de hoy o después
        }
      }
    })

    if (todaysOrdersCount < MAX_DAILY_ORDERS) {
      return next()
    }

    return res.status(429).send(`You have reached the maximum allowed limit of ${MAX_DAILY_ORDERS} orders per day.`)
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 5. Evitar nombres de restaurantes duplicados para un mismo propietario (Componente: `RestaurantMiddleware`)
*Contexto:* Mientras que usar `unique: true` en la base de datos impediría que existan dos restaurantes con el mismo nombre en *toda* la aplicación (e.g. dos 'Telepizza'), aquí buscamos una regla de negocio diferente: "Un mismo owner no puede ponerle el mismo nombre a dos restaurantes suyos para no crear ambigüedad, pero sí puede haber otro del mismo nombre de otro dueño lejano".

```javascript
import { Restaurant } from '../models/models.js'
import { Op } from 'sequelize'

const checkNoDuplicateRestaurantNameForOwner = async (req, res, next) => {
  try {
    // Extraemos el nombre que quiere poner u actualizar
    const { name } = req.body
    
    if (!name) return next() // Si no está actualizando el nombre, pasa largo

    const existingRestaurant = await Restaurant.findOne({
      where: {
        userId: req.user.id, // Pertenece al usuario activo
        name: name,
        id: {
          [Op.ne]: req.params.restaurantId || null // Ignorar el restaurante actual si es un PUT/edición
        }
      }
    })

    if (!existingRestaurant) {
      return next()
    }

    return res.status(409).send('You already have another restaurant registered with that exact name.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

User: haz 5 mas

GitHub Copilot: Aquí tienes **otras 5 propuestas de middlewares**. En esta ocasión, están enfocadas en el cruce de datos entre varios modelos (consultas complejas), políticas anti-fraude y protección de datos críticos, escenarios que suelen ser los más difíciles en los exámenes prácticos:

### 1. Sistema Anti-Troll: Bloquear pedidos si el cliente tiene muchas cancelaciones (Componente: `OrderMiddleware`)
*Contexto:* Un sistema de seguridad de negocio. Si a lo largo de un examen añaden el campo `cancelledAt` a los pedidos (Orders), te podrían pedir que un cliente no pueda hacer **nuevos pedidos** si ha cancelado más de 3 pedidos de forma histórica en la plataforma.

```javascript
import { Order } from '../models/models.js'
import { Op } from 'sequelize'

const checkCustomerNotBlockedByCancellations = async (req, res, next) => {
  try {
    const MAX_CANCELLATIONS = 3

    // Contamos cuántos pedidos ha cancelado este usuario
    const cancelledOrdersCount = await Order.count({
      where: {
        userId: req.user.id,
        cancelledAt: { [Op.not]: null } // Suponiendo que el examen añadió este campo
      }
    })

    if (cancelledOrdersCount < MAX_CANCELLATIONS) {
      return next()
    }

    return res.status(403).send('Your account has been temporarily blocked from placing new orders due to excessive cancellations.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 2. Validar rebajas lógicas: El precio de promoción no puede superar al precio original (Componente: `ProductMiddleware`)
*Contexto:* Si el examen trata de añadir ofertas, te pedirán que valides la coherencia de los datos. Un producto no puede ser creado o actualizado con un "precio de oferta" que sea mayor o igual al precio normal.

```javascript
import { Product } from '../models/models.js'

const checkPromotionalPriceIsValid = async (req, res, next) => {
  try {
    // Obtenemos los precios del body (si se están enviando)
    const { price, promotionalPrice } = req.body
    
    // Si no se envía precio promocional, la petición es válida (pasa largo)
    if (!promotionalPrice) {
      return next()
    }

    // Buscamos el producto actual para rellenar los datos que no vengan en el body
    const currentProduct = req.params.productId ? await Product.findByPk(req.params.productId) : null
    
    // El precio de referencia será el que venga en el body, o el que ya tiene el producto en BBDD
    const referencePrice = price ? parseFloat(price) : parseFloat(currentProduct.price)
    const promoPrice = parseFloat(promotionalPrice)

    if (promoPrice < referencePrice) {
      return next() // Todo correcto, es más barato
    }

    return res.status(409).send('The promotional price must be strictly lower than the standard price.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 3. Exigir reputación mínima para promocionar un restaurante (Componente: `RestaurantMiddleware`)
*Contexto:* Un examen podría introducir la opción de que los dueños "destaquen" (`isPromoted`) sus restaurantes en la aplicación. La regla de negocio avanzada sería: "El sistema no permite destacar un restaurante si su valoración media (calculada a partir de las Reviews de los clientes) es inferior a 4 estrellas".

```javascript
import { Restaurant, Review } from '../models/models.js'

const checkRestaurantRatingForPromotion = async (req, res, next) => {
  try {
    // Si el usuario no está intentando promocionar el restaurante, dejamos pasar
    if (!req.body.isPromoted) {
      return next()
    }

    // Calculamos el promedio de puntuación (rating) de ese restaurante usando una función de agregación de Sequelize
    const averageRating = await Review.aggregate('rating', 'avg', {
      where: { restaurantId: req.params.restaurantId }
    })

    // Si aún no hay valoraciones, `averageRating` será null
    const finalRating = averageRating ? parseFloat(averageRating) : 0

    if (finalRating >= 4.0) {
      return next()
    }

    return res.status(409).send('Only restaurants with an average rating of 4.0 or higher can be promoted.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 4. Proteger entidades por defecto o "System Core" (Componente: `ProductCategoryMiddleware` o `RestaurantCategoryMiddleware`)
*Contexto:* En los seeds de la base de datos se suele inyectar una categoría "Generica" (Ej. id: 1) a la que van los productos que no tienen otra categoría. Un administrador (el rol que suele gestionar categorías) no debe poder borrar ni editar nunca esta categoría base.

```javascript
const checkCategoryIsNotProtected = async (req, res, next) => {
  try {
    const PROTECTED_CATEGORY_ID = 1 // Asumimos que esta categoría (ej: "Sin Categoría") es estructural

    // Comprobamos si la ruta tiene el parámetro de id y coincide con el protegido
    // Recuerda hacer un parse a Number porque los params de la ruta siempre llegan como Strings
    if (Number(req.params.productCategoryId) !== PROTECTED_CATEGORY_ID) {
      return next()
    }

    return res.status(403).send('Action forbidden. This is a protected system category and cannot be modified or deleted.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 5. Antigüedad mínima de la cuenta para poner valoraciones (Componente: `ReviewMiddleware`)
*Contexto:* Para evitar el "review bombing" (creación masiva de bots que se registran y puntúan con 1 estrella negativamente al instante). La regla dicta: "Un cliente solo puede dejar una review si su cuenta fue creada hace más de 10 días".

```javascript
const checkUserAccountAntiquity = async (req, res, next) => {
  try {
    const TEN_DAYS_MS = 10 * 24 * 60 * 60 * 1000
    
    // Obtenemos el usuario que hace la petición a través del token JWT en req.user
    const userCreatedAt = new Date(req.user.createdAt)
    const now = new Date()

    const accountAge = now - userCreatedAt

    if (accountAge >= TEN_DAYS_MS) {
      return next()
    }

    return res.status(403).send('Your account must be at least 10 days old to post a review.')
  } catch (err) {
    // Si req.user no viniera (error interno), lo capturamos
    return res.status(500).send(err.message)
  }
}
```

User: haz 5 mas

GitHub Copilot: Aquí tienes **5 propuestas más** de middlewares resueltos. En este caso nos centraremos en **lógicas temporales finas**, **validaciones relacionadas con el registro/baja de usuarios** y **control de atributos booleanos (badges o etiquetas de negocio)**, que son el pan de cada día en los exámenes de ampliar APIs:

### 1. Período de gracia para editar un pedido (Componente: `OrderMiddleware`)
*Contexto:* Un cliente no debería poder entrar a editar su pedido (cambiar productos, dirección, etc.) 2 horas después de pedirlo. El examen podría pedir: "El usuario solo puede modificar su pedido durante los primeros 5 minutos tras su creación".

```javascript
import { Order } from '../models/models.js'

const checkOrderEditTimeframe = async (req, res, next) => {
  try {
    const order = await Order.findByPk(req.params.orderId)
    
    if (!order) {
      return res.status(404).send('Order not found')
    }

    const FIVE_MINUTES_MS = 5 * 60 * 1000
    const timeSinceCreation = new Date() - new Date(order.createdAt)

    if (timeSinceCreation <= FIVE_MINUTES_MS) {
      return next()
    }
    
    return res.status(409).send('The 5-minute grace period to edit your order has expired.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 2. Evitar borrar la cuenta de cliente si tiene pedidos en tránsito (Nuevo componente o añadir a: `UserMiddleware`)
*Contexto:* Un usuario "Customer" quiere darse de baja de la aplicación (borrar su perfil), pero acaba de hacer un pedido y no lo ha recibido. Se exige proteger la integridad impidiendo el borrado hasta que el pedido acabe.

```javascript
import { Order } from '../models/models.js'

const checkCustomerHasNoActiveOrdersForDeletion = async (req, res, next) => {
  try {
    // Buscamos si el usuario que intenta borrarse tiene pedidos no entregados
    const activeOrdersCount = await Order.count({
      where: {
        userId: req.user.id,
        deliveredAt: null
      }
    })

    if (activeOrdersCount === 0) {
      return next()
    }

    return res.status(409).send('You cannot delete your account while you have active orders pending delivery.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 3. Validar cupones de "Primer Pedido" (Componente: `OrderMiddleware`)
*Contexto:* Imagina que los pedidos ahora aceptan un `promoCode` en el body. Si un cliente malicioso intenta usar el código "WELCOME" en su quinto pedido, el backend debe bloquearlo validando su historial de pedidos.

```javascript
import { Order } from '../models/models.js'

const checkWelcomePromoCodeValid = async (req, res, next) => {
  try {
    const { promoCode } = req.body
    
    // Si no está usando el código de bienvenida, dejamos pasar
    if (promoCode !== 'WELCOME') {
      return next()
    }

    // Comprobamos si el usuario ya tiene pedidos previos en la base de datos
    const userOrdersCount = await Order.count({
      where: { userId: req.user.id }
    })

    if (userOrdersCount === 0) {
      return next() // Es su primer pedido
    }

    return res.status(409).send('The WELCOME promo code is only valid for your very first order.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 4. Validar etiquetas "Badge" mediante su contenido (Componente: `RestaurantMiddleware`)
*Contexto:* El examen añade un booleano `isVegetarianFriendly` al Restaurante, pero la regla de negocio exige: "Un restaurante NO puede declararse como apto para vegetarianos si en su carta no tiene al menos un producto marcado con el flag `isVegetarian: true`".

```javascript
import { Product } from '../models/models.js'

const checkMenuHasVegetarianOptionToClaimBadge = async (req, res, next) => {
  try {
    // Solo validamos si está intentando activar explícitamente el flag a true
    if (req.body.isVegetarianFriendly !== true) {
      return next()
    }

    // Buscamos si tiene al menos un producto vegetariano
    const vegetarianProductsCount = await Product.count({
      where: {
        restaurantId: req.params.restaurantId,
        isVegetarian: true // asumiendo que el modelo Product tiene este campo
      }
    })

    if (vegetarianProductsCount > 0) {
      return next()
    }

    return res.status(409).send('Cannot claim vegetarian-friendly status without having at least one vegetarian product.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 5. Límite de exclusividad: Solo una reseña "fijada" por restaurante (Componente: `ReviewMiddleware`)
*Contexto:* Como dueño del restaurante, puedes fijar (`isPinned: true`) una reseña para que salga siempre la primera en la app (típico en redes sociales). La restricción es que solo puede haber 1 fijada. Si intenta fijar una nueva sin desfijar la anterior, salta un error.

```javascript
import { Review } from '../models/models.js'

const checkPinnedReviewLimit = async (req, res, next) => {
  try {
    // Si la petición no es para fijar la reseña, pasa largo
    if (req.body.isPinned !== true) {
      return next()
    }

    const reviewToPin = await Review.findByPk(req.params.reviewId)
    if (!reviewToPin) {
      return res.status(404).send('Review not found')
    }

    // Contamos si este restaurante ya tiene una reseña fijada
    const pinnedReviewsCount = await Review.count({
      where: {
        restaurantId: reviewToPin.restaurantId,
        isPinned: true
      }
    })

    if (pinnedReviewsCount === 0) {
      return next()
    }

    return res.status(409).send('You can only pin one review at a time. Please unpin your current review first.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

User: haz 5 dificiles

GitHub Copilot: Aquí tienes **5 middlewares de nivel avanzado (difíciles)**. Estos escenarios son típicos de las preguntas "trampa" o de sobresaliente en los exámenes, ya que exigen cruzar múltiples tablas (joins de 2 o más niveles), realizar cálculos matemáticos combinando la base de datos con el `body`, y manejar múltiples condiciones a la vez.

### 1. Borrado en Cascada Seguro: Proteger Categorías con Pedidos Activos (3 Niveles de Relación)
*Contexto:* Un administrador quiere borrar una Categoría de Restaurantes (`RestaurantCategory`). No basta con comprobar si la categoría tiene restaurantes (eso sería fácil). Se permite borrarla si tiene restaurantes, **pero no si alguno de esos restaurantes tiene "pedidos pendientes"**.
*Complejidad:* Tienes que buscar pedidos a través de restaurantes desde la categoría.

```javascript
import { Restaurant, Order } from '../models/models.js'

const checkCategoryRestaurantsHaveNoActiveOrders = async (req, res, next) => {
  try {
    // Buscamos si hay algún restaurante de esta categoría que tenga pedidos sin entregar
    const activeOrdersInCategoria = await Order.count({
      include: {
        model: Restaurant,
        as: 'restaurant',
        where: { restaurantCategoryId: req.params.restaurantCategoryId },
        required: true // Hace un INNER JOIN para filtrar pedidos de esta categoría
      },
      where: {
        deliveredAt: null // Tienen que ser pedidos activos
      }
    })

    if (activeOrdersInCategoria === 0) {
      return next() // No hay pedidos activos, se puede borrar
    }

    return res.status(409).send('Cannot delete category: Some restaurants within this category have active orders pending delivery.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 2. Validación Anti-Spoofing de Importe Mínimo para Envío Gratis (Cálculo Seguro)
*Contexto:* Al crear un pedido, el cliente envía un booleano `applyFreeShipping: true`. La regla exige que el coste total real sumado supere los 40€.
*Complejidad:* **Nunca** te puedes fiar del precio que viene en el frontend. Tienes que extraer los IDs del `body`, ir a la base de datos, sacar los precios reales de cada producto, multiplicarlos por la cantidad solicitada y validarlo.

```javascript
import { Product } from '../models/models.js'

const checkFreeShippingEligibility = async (req, res, next) => {
  try {
    // Si no pide envío gratis, no hay nada que validar aquí
    if (!req.body.applyFreeShipping) {
      return next()
    }

    const MINIMUM_FOR_FREE_SHIPPING = 40.0
    const { products } = req.body // asumiendo [{productId: 1, quantity: 2}, {...}]
    
    let totalRealCost = 0

    // Calculamos consultando la BD para evitar que el usuario manipule los precios
    for (const item of products) {
      const dbProduct = await Product.findByPk(item.productId)
      if (!dbProduct) return res.status(404).send(`Product ${item.productId} not found`)
      
      totalRealCost += dbProduct.price * item.quantity
    }

    if (totalRealCost >= MINIMUM_FOR_FREE_SHIPPING) {
      return next()
    }

    return res.status(409).send(`Free shipping requires a minimum order of ${MINIMUM_FOR_FREE_SHIPPING}€. Your current total is ${totalRealCost}€.`)
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 3. Evitar "Review Bombing": Exigir Fidelidad para reseñas de 1 estrella
*Contexto:* Un sistema para proteger a los restaurantes. Un usuario solo puede dejar una reseña muy negativa (`rating <= 2`) si es un "cliente habitual" (ha recibido al menos 3 pedidos entregados de ese restaurante). Si es su primer pedido, no se le permite poner menos de 3 estrellas.
*Complejidad:* Condicional doble. Depende del dato que viene en el `body` (`rating`) y del histórico acumulado del usuario.

```javascript
import { Order } from '../models/models.js'
import { Op } from 'sequelize'

const checkFidelityForNegativeReviews = async (req, res, next) => {
  try {
    const { rating } = req.body
    
    // Si la nota es 3 o más, o no se envía nota, dejamos pasar (no es crítica)
    if (!rating || rating >= 3) {
      return next()
    }

    // Buscamos cuántos pedidos ha finalizado este cliente en el restaurante
    const deliveredOrdersCount = await Order.count({
      where: {
        restaurantId: req.params.restaurantId,
        userId: req.user.id,
        deliveredAt: { [Op.not]: null }
      }
    })

    if (deliveredOrdersCount >= 3) {
      return next()
    }

    return res.status(403).send('To leave a review of 2 stars or less, you must have completed at least 3 orders with this restaurant.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 4. Cierre Condicionado del Restaurante (Agrupación de Reglas de Negocio)
*Contexto:* Un dueño quiere "desactivar" o poner su restaurante `offline`. Para evitar problemas, el examen exige que se cumplan dos condiciones obligatorias simultáneamente: No debe tener NINGÚN pedido pendiente **y** su nota media no debe haber bajado de 2 estrellas.
*Complejidad:* Requiere combinar consultas a dos tablas diferentes (`Order` y `Review`) antes de tomar la decisión.

```javascript
import { Order, Review } from '../models/models.js'

const checkSafeToGoOffline = async (req, res, next) => {
  try {
    // Si no está intentando cambiar el estado a offline, ignoramos
    if (req.body.status !== 'offline') {
      return next()
    }

    const restaurantId = req.params.restaurantId

    // 1. Revisar si hay pedidos activos (sin entregar)
    const activeOrders = await Order.count({
      where: { restaurantId, deliveredAt: null }
    })
    
    if (activeOrders > 0) {
      return res.status(409).send('Cannot go offline: You still have active orders to deliver.')
    }

    // 2. Revisar si tiene problemas reputacionales que obliguen a mantenerlo visible (ej. para administradores)
    const averageRatingRaw = await Review.aggregate('rating', 'avg', {
      where: { restaurantId }
    })
    const averageRating = averageRatingRaw ? parseFloat(averageRatingRaw) : 5.0

    if (averageRating < 2.0) {
      return res.status(409).send('Cannot hide restaurant: Your average rating is critically low (under 2.0) and must be reviewed by an Admin.')
    }

    return next()
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 5. Auditoría de Catálogo: Restringir subidas masivas de precio (Control Anti-Abuso)
*Contexto:* Un dueño intenta editar un producto usando `PUT /products/:productId`. El examen pide que "un dueño no puede aumentar el precio de un producto en un porcentaje mayor al 50% de su precio original de golpe, para evitar estafas inflacionarias a los usuarios que repiten pedidos".
*Complejidad:* Requiere obtener el registro original de la base de datos y hacer cálculo de porcentajes matemáticos comparándolos con el `body` entrante, verificando qué ocurre si el campo es omitido.

```javascript
import { Product } from '../models/models.js'

const checkPriceGougingLimit = async (req, res, next) => {
  try {
    const incomingPrice = req.body.price

    // Si la petición no cambia el precio, seguimos
    if (incomingPrice === undefined) {
      return next()
    }

    const currentProduct = await Product.findByPk(req.params.productId)
    if (!currentProduct) {
      return res.status(404).send('Product not found')
    }

    const oldPrice = parseFloat(currentProduct.price)
    const newPrice = parseFloat(incomingPrice)

    // Calculamos el incremento (ej: si valía 10 y pasa a 15, es un 50%)
    // Límite máximo permitido: 1.5 veces el precio antiguo(+50%)
    const maxAllowedPrice = oldPrice * 1.50

    if (newPrice <= maxAllowedPrice) {
      return next()
    }

    const maxIncreaseAllowed = maxAllowedPrice.toFixed(2)
    return res.status(409).send(`Price increase rejected. You cannot raise the price above ${maxIncreaseAllowed}€ (maximum 50% increase at once).`)
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

User: ahora 5 sencillas

GitHub Copilot: Aquí tienes **5 middlewares de nivel básico/sencillo**. Estos son el tipo de ejercicios "calientamotores" en los exámenes. Se caracterizan por hacer **una sola búsqueda simple** en la base de datos o por limitarse a **validar datos directamente desde la petición (`req.body`)** sin cruzar tablas.

### 1. Comprobar que el nombre de una categoría no se repite al crearla (Componente: `ProductCategoryMiddleware`)
*Contexto:* Un caso clásico de unicidad. Antes de crear o actualizar una categoría, debes asegurarte de que ningún otro registro en la base de datos tenga ya exactamente ese nombre.

```javascript
import { ProductCategory } from '../models/models.js'

const checkCategoryNameIsUnique = async (req, res, next) => {
  try {
    const existingCategory = await ProductCategory.findOne({
      where: { name: req.body.name }
    })

    if (!existingCategory) {
      return next() // No existe, se puede crear
    }

    return res.status(409).send('A category with this name already exists.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 2. Validar que el restaurante padre existe antes de añadir un producto (Componente: `ProductMiddleware`)
*Contexto:* Muchos exámenes piden explicitly validar manualmentela integridad referencial, es decir: "Asegúrate de que cuando un dueño crea un producto, el ID del restaurante que envía en el body corresponde a un restaurante que realmente existe".

```javascript
import { Restaurant } from '../models/models.js'

const checkRestaurantExists = async (req, res, next) => {
  try {
    const restaurant = await Restaurant.findByPk(req.body.restaurantId)

    if (restaurant) {
      return next() // El restaurante existe
    }

    return res.status(404).send('The specified restaurant does not exist.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 3. Límite local de unidades de un mismo producto (Componente: `OrderMiddleware`)
*Contexto:* Un middleware puede no necesitar consultar a la base de datos. En este escenario simple, se pide limitar que un cliente no pueda solicitar más de 10 unidades de un *mismo* producto en una transacción, iterando el `req.body`.

```javascript
const checkMaxQuantityPerProduct = async (req, res, next) => {
  try {
    const { products } = req.body // [{productId: 1, quantity: 15}, ...]
    
    // Buscamos si algún producto del array supera el límite de 10
    const hasExceededQuantity = products.some(product => product.quantity > 10)

    if (!hasExceededQuantity) {
      return next()
    }

    return res.status(409).send('You cannot order more than 10 units of the same product.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 4. Impedir operaciones si un producto está oculto/inactivo (Componente: `ProductMiddleware`)
*Contexto:* Si el modelo `Product` tiene un campo booleano `isVisible` (o `status`), un examen básico puede pedir que no se pueda interactuar (por ejemplo, añadir a un carrito) con un producto si no está visible.

```javascript
import { Product } from '../models/models.js'

const checkProductIsVisible = async (req, res, next) => {
  try {
    const product = await Product.findByPk(req.params.productId)
    
    if (!product) {
      return res.status(404).send('Product not found')
    }

    // Comprobación de un booleano directo
    if (product.isVisible === true) {
      return next()
    }

    return res.status(409).send('This product is currently hidden or inactive.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 5. Control de texto estructurado anti-spam (Componente: `ReviewMiddleware`)
*Contexto:* Además de chequear la base de datos, un examen te puede pedir una validación simple de longitud o contenido condicionado. "Si la valoración (`rating`) es menor a 3 estrellas, se obliga al usuario a dejar un comentario de, al menos, 20 caracteres explicando el motivo".

```javascript
const checkCommentRequiredForLowRating = async (req, res, next) => {
  try {
    const { rating, comment } = req.body

    // Si la puntuación es 3 o más, nos da igual si no hay comentario
    if (rating >= 3) {
      return next()
    }

    // Si la puntuación es menor de 3, comprobamos la longitud del comentario
    if (comment && comment.trim().length >= 20) {
      return next()
    }

    return res.status(409).send('Low ratings (1 or 2 stars) must include a comment of at least 20 characters explaining the issue.')
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

User: finalmente, desarrolla un metodo que sirva como un plano para abordar cualquier problema de funciones para middlewares

GitHub Copilot: Para resolver **cualquier middleware** en un examen de backend con Express y Sequelize, el secreto no está en memorizar código, sino en seguir un **plan de acción estructurado**. 

A continuación te presento el **"Método de los 6 Pasos"**, un plano arquitectónico que te guiará desde que lees el enunciado hasta que escribes la última llave.

### El Método de los 6 Pasos para Middlewares

#### Paso 1: Identifica a los actores (¿Qué necesito y de dónde viene?)
Antes de escribir nada, lee el enunciado y responde estas 3 preguntas:
1. **¿A quién afecta?** (El ID suele venir por la URL: `req.params.restaurantId`).
2. **¿Qué quieren hacerle?** (Los nuevos datos vienen por `req.body`).
3. **¿Quién intenta hacerlo?** (El usuario logueado está en `req.user`).

#### Paso 2: Construye el "Esqueleto Defensivo"
Todo middleware que toca la base de datos debe tener esta estructura exacta. Escríbela siempre lo primero, te asegurará no cometer errores fatales que tumben el servidor.

```javascript
const checkExamRule = async (req, res, next) => {
  try {
    // Aquí irá tu magia (Pasos 3, 4 y 5)
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

#### Paso 3: Filtro previo ("Early Return")
A veces el middleware solo debe actuar si intentan cambiar algo específico (ej. "solo verificar si intenta destacar un producto"). Si la petición no busca hacer eso, déjala pasar para ahorrar búsquedas en base de datos.
*Ejemplo:* `if (req.body.isPromoted === undefined) return next()`

#### Paso 4: Habla con la Base de Datos (Consultar)
Usa los datos de `req.params` o `req.body` para buscar la verdad absoluta usando Sequelize.
* **Si necesitas saber si algo existe o ver sus datos:** Usa `Model.findByPk()` o `Model.findOne()`.
* **Si solo necesitas saber cuántos hay para un límite:** Usa `Model.count()`. ¡Es más rápido porque no trae todos los objetos!
* **Si necesitas datos de otra tabla relacionada:** Usa la propiedad `include`.

#### Paso 5: La Condición "Puerta" (La lógica de negocio)
Traduce el texto del examen a una condición `if` matemática o booleana. 
* *Regla de oro:* En los middlewares, **formula el `if` en positivo** (cuándo debe triunfar y dejar pasar al usuario).

#### Paso 6: Resolver (Aprobar o Bloquear)
Si se cumple la condición, usa `return next()`. Si no, expulsa la petición y aplica **el código HTTP correcto** (a los correctores les encanta que uses el correcto):
* `403 (Forbidden)`: Problemas de permisos o reglas de seguridad relacionadas con el usuario.
* `404 (Not Found)`: Si al buscar con findByPk la cosa no existe.
* `409 (Conflict)`: El usuario tiene permiso, el objeto existe, pero la regla de negocio (la condición física del sistema) lo impide (Ej. "no puedes borrar si hay pedidos").

---

### 📝 EL PLANTILLÓN UNIVERSAL (Cópialo y úsalo)

Este es el Blueprint. Literalmente puedes copiar esta estructura mental para resolver el 100% de los middlewares de este tipo de exámenes:

```javascript
import { ModeloPrincipal /*, OtrosModelos */ } from '../models/models.js'

const checkAnyExamRule = async (req, res, next) => {
  try {
    // PASO 3: Filtro previo (Opcional) 
    // ¿Me importa esta acción? Si no, adiós.
    /* 
    if (!req.body.algoImportante) {
      return next() 
    } 
    */

    // PASO 4: Base de datos (Traer datos)
    // Extraemos de req.params, req.body o req.user
    const entityId = req.params.entityId
    const entity = await ModeloPrincipal.findByPk(entityId, {
      // include: { model: OtroModelo, as: 'relacion' } // Opcional si buscas hijos
    })

    // Sub-paso vital: Comprobar si existe para evitar que entity.campo explote
    if (!entity) {
      return res.status(404).send('Entity not found')
    }

    // PASO 5: La Condición "Puerta"
    // Hacemos que "isRulePassed" sea TRUE cuando todo está bien
    const isRulePassed = /* Escribe aquí la magia: ej. entity.estado === 'abierto' */ ;

    // PASO 6: Resolver (Actuar de Portero de Discoteca)
    if (isRulePassed) {
      return next() // Todo en orden, pasamos al controlador
    } 
    
    // Si llegamos aquí, la regla falló. Bloqueamos.
    return res.status(409).send('Explicación clara de por qué ha sido bloqueado.')

  } catch (err) {
    // PASO 2: Catch genérico obligatorio
    return res.status(500).send(err.message)
  }
}

export { checkAnyExamRule }
```

### ¿Cómo entrenar con este método?
La próxima vez que veas un problema haz esto mentalmente:
1. ¿A quién afecta? *A un restaurante (`req.params.restaurantId`).*
2. ¿Qué modelo necesito? *El restaurante para ver si está inactivo.*
3. Escribo un `findByPk`.
4. Hago `if (restaurante.status === 'activo') return next()`; 
5. Si no, devuelvo `409("Está inactivo")`.

Si interiorizas esta plantilla mental y el significado de los parámetros request (`req`), no habrá regla de negocio, por extraña que sea, que no puedas plasmar en código en código.