# Parte 1

## Migrations

### Rellenar Migrations

Plantilla FK
```javascript
userId: {
        allowNull: false,
        type: Sequelize.INTEGER,
        onDelete: 'CASCADE',
        references: {
          model: {
            tableName: 'Users'
          },
          key: 'id'
        }
      }
```
CreatedAt y UploadedAt (añadir siempre)

```javascript
createdAt: {
    allowNull: false,
    type: Sequelize.DATE,
    defaultValue: new Date()
    },
updatedAt: {
    allowNull: false,
    type: Sequelize.DATE,
    defaultValue: new Date()
    }
```
## Models

### Copiar propiedades a model menos id, cambiando Sequelize._TIPO_ por Datatypes._TIPO_

### Añadir BelongsTo y HasMany, así como el opuesto en la tabla contraria

![lkmasldkfmlasdkmf](image.png)

```javascript
models/tabla1.js

    const loadModel = (sequelize, DataTypes) => {
    class Tabla1 extends Model {
        static associate (models) {
  
        Tabla1.hasMany(models.Tabla2, { foreignKey: 'tabla1Id', as: 'tablas2' })    //la fk es el 1 de la relacion
        Tabla1.belongsTo(models.Tabla3, { foreignKey: 'tabla3Id', as: 'tablas3' })  //la fk es el 1 de la relacion
        Tabla1.belongsToMany(models.Tabla4, { as: 'tablas4', through: Tabla1Tabla4 }, { onDelete: 'cascade' }) //onDelete se pone en el lado que correcto

            }
        }
    }

models/tabla2.js

    const loadModel = (sequelize, DataTypes) => {
    class Tabla2 extends Model {
        static associate (models) {
  
        Tabla2.belongsTo(models.Tabla1, { foreignKey: 'tabla1Id', as: 'tablas1' })    //misma fk

            }
        }
    }

models/tabla3.js

    const loadModel = (sequelize, DataTypes) => {
    class Tabla3 extends Model {
        static associate (models) {
  
        Tabla3.hasMany(models.Tabla1, { foreignKey: 'tabla3Id', as: 'tablas1' })    //misma fk

            }
        }    
    }

models/tabla4.js

    const loadModel = (sequelize, DataTypes) => {
    class Tabla4 extends Model {
        static associate (models) {
  
            Tabla4.belongsToMany(models.Tabla1, { as: 'tablas1', through: Tabla1Tabla4 })

            }
        }    
    }
```

### añadir propiedades derivadas 
Algunos ejemplos: (hecho con ia)
Para calcular propiedades derivadas en Sequelize (como medias, sumatorios o estados calculados), existen diferentes estrategias dependiendo de si el dato se puede calcular con la información que ya tiene el modelo, o si requiere hacer consultas extra a la base de datos.

Aquí tienes las plantillas para los casos más comunes que te pueden pedir:

### 1. Plantilla: Método de Instancia Asíncrono (El caso que pides de la nota media)
Se usa cuando necesitas hacer una consulta a modelos relacionados. Es exactamente igual que el método `getAverageServiceTime()` que ya tienes en `Restaurant.js`. 

**Dónde se pone:** Dentro de la clase del modelo, justo debajo de `static associate()`.

```javascript
// Ejemplo en src/models/Restaurant.js
async getAverageRating () {
  try {
    // 1. Obtener todas las reviews asociadas a este restaurante
    // (Asumiendo que has definido la relación 'reviews' en asocciate)
    const reviews = await this.getReviews()
    
    // 2. Si no hay reviews, devolvemos 0 o null
    if (!reviews || reviews.length === 0) {
      return 0
    }
    
    // 3. Calcular la media (sumatorio de notas / cantidad de reviews)
    const totalScore = reviews.reduce((acc, review) => acc + review.score, 0)
    const average = totalScore / reviews.length
    
    return parseFloat(average.toFixed(2)) // Redondear a 2 decimales
  } catch (err) {
    return err
  }
}
```
*Uso en un controlador:* `const rating = await miRestaurante.getAverageRating();`

### 2. Plantilla: Campo `VIRTUAL` (Cálculos síncronos simples)
Se usa cuando **NO** necesitas ir a la base de datos porque los atributos necesarios ya están cargados en el modelo. No existe en la tabla real de la BD, pero Sequelize la devuelve en los JSON. (Es lo que usa tu modelo `Order.js` para el `status`).

**Dónde se pone:** Dentro de la validación de `init({})`, como un campo normal.

```javascript
// Ejemplo: Calcular el coste total de un pedido (precio de los productos + gastos de envío)
totalCost: {
  type: DataTypes.VIRTUAL,
  get () {
    // Es posible que algunos valores sean null, por eso asegurar con fallback a 0
    const currentPrice = this.price || 0
    const shipping = this.shippingCosts || 0
    return currentPrice + shipping
  }
},
// Otro ejemplo: Booleano para saber si un pedido va con retraso
isDelayed: {
  type: DataTypes.VIRTUAL,
  get () {
    if (!this.startedAt || this.deliveredAt) return false
    // Si han pasado más de 60 minutos desde que empezó y no se ha entregado
    const minutesSinceStart = moment().diff(moment(this.startedAt), 'minutes')
    return minutesSinceStart > 60
  }
}
```

### 3. Plantilla: Calcular propiedad con una Subconsulta (El método óptimo)
Aunque el "Método de Instancia" del punto 1 funciona bien para consultar un solo restaurante, si en el router haces un `findAll()` de 50 restaurantes e intentas llamar al método 50 veces, colapsarás la base de datos (Problema N+1). Para esto te pueden pedir usar literales de Sequelize en el **Controlador**.

**Dónde se pone:** En el Controlador (ej. `RestaurantController.js`), dentro de las opciones de consulta del `findAll` o `findByPk`.

```javascript
import { sequelize } from '../models/models.js' // Necesitas importar sequelize

// Dentro de la función del controlador:
const restaurants = await Restaurant.findAll({
  attributes: {
    // include añade este nuevo campo virtual a los que ya trae Restaurant (name, address, etc)
    include: [
      [
        // Subconsulta SQL que se ejecuta directamente en el motor de base de datos
        sequelize.literal(`(
          SELECT COALESCE(AVG("score"), 0)
          FROM "Reviews" AS "review"
          WHERE "review"."restaurantId" = "Restaurant"."id"
        )`),
        'averageRating' // El nombre de la propiedad derivada en el JSON resultante
      ]
    ]
  }
})
```

### 4. Plantilla: Cálculo mediante Hooks (Triggers)
A veces, en lugar de calcular al vuelo una nota media cada vez que un usuario abre la app (lo cual es lento), el profesor puede pedirte que el `Restaurante` tenga una columna física en BD llamada `averageRating` y que ésta **se actualice sola** cada vez que alguien crea una nueva Review.

**Dónde se pone:** En el modelo hijo que dispara la acción (ej: `Review.js`), debajo del `init`.

```javascript
// En src/models/Review.js

Review.addHook('afterCreate', async (review, options) => {
  try {
    // Cuando se crea una review, buscamos el restaurante asociado
    const restaurant = await sequelize.models.Restaurant.findByPk(review.restaurantId)
    
    // Obtenemos todas sus notas actuales para recalcular
    const allReviews = await sequelize.models.Review.findAll({
      where: { restaurantId: restaurant.id }
    })
    
    const sum = allReviews.reduce((acc, curr) => acc + curr.score, 0)
    const newAverage = sum / allReviews.length
    
    // Guardamos la nueva propiedad derivada físicamente en el restaurante
    restaurant.averageRating = newAverage
    await restaurant.save({ transaction: options.transaction })
    
  } catch (error) {
    console.error('Error actualizando nota media', error)
  }
})
```

### Resumen para el examen:
1. Si te piden una **propiedad en el JSON basándose en datos del mismo registro**: Usa `DataTypes.VIRTUAL` en el modelo.
2. Si te piden un **método `modelo.getAlgo()`**: Haz un `async miPropiedad()` debajo de las asociaciones de la Clase.
3. Si te piden que **el listado incluya de serie un cálculo eficiente de hijos relacionados**: Usa `sequelize.literal` dentro del `attributes: { include: [] }` del controlador.

# Parte 2

## Routes
Añadir rutas

```javascript
app.route('/path') //the endpoint path
    .get( 
      EntityController.index) 
    .post(
      EntityController.create) 

app.route('/path/:cosaId') 
    .put(
      EntityController.update) 
    .delete( 
      EntityController.destroy) 

app.route('/path/:cosaId/hacerAlgo') //para cambiar UNA propiedad de un elemento concreto
    .patch(
      EntityController.hacerAlgo)
```

Importar cosas necesarias:

```javascript
// siempre igual
import { hasRole, isLoggedIn } from '../middlewares/AuthMiddleware.js'
import { checkEntityExists } from '../middlewares/EntityMiddleware.js'
import { handleFilesUpload } from '../middlewares/FileHandlerMiddleware.js'
import { handleValidation } from '../middlewares/ValidationHandlingMiddleware.js'
// Poner nombre correcto
import * as ENTIDADValidation from '../controllers/validation/ENTIDADValidation.js'
import * as ENTIDADMiddleware from '../middlewares/ENTIDADMiddleware.js'
```

Añadir Middlewares en este orden

- Se necesita estar logeado?
    + isLoggedIn
- Se necesita un rol en concreto?
    + hasRole('rol')
- Se necesita comprobar algo mas con alguna funcion (hecha o por hacer) del middleware de la entidad? (si es propietario del restaurante, creador de la review, si la orden esta vacia...)
    + EntidadMiddleware.funcion
- Se necesita subir algun archivo?
    + handleFilesUpload(['archivo1','archivo2'], process.env.CARPETA) //el nombre de la carpeta esta en .env
- Vas a modificar o borrar algo que necesitas que existe?
    + checkEntityExists(Entidad, 'entidadId')
- Se va a crear o actualizar algo?
    + EntidadValidation.create // (o .update)
    + handleValidation

## Controllers

Index (get)
```javascript
const index = async function (req, res) {
  try {
    const elems = await Element.findAll(
      {
        attributes: { exclude: ['userId'] },
        include:include: //propiedades que quieres mostrar
      }
    )
    res.json(elems)
  } catch (err) {
    res.status(500).send(err)
  }
}
```

Show (get, 1 elemento concreto)
```javascript
const show = async function (req, res) {
  try {
    const elem = await Elemento.findByPk(req.params.elementoId, {
      attributes: { exclude: ['userId'] },
      include: //propiedades que quieres mostrar
        }
    )
    res.json(elem)
  } catch (err) {
    res.status(500).send(err)
  }
}
```

create (post)
```javascript
const create = async function (req, res) {
  const newElem = Element.build(req.body)
  try {
    newElem.userId = req.user.id // usuario actualmente autenticado
    const elem = await newElem.save()
    res.json(elem)
  } catch (err) {
    res.status(500).send(err)
  }
}
```

update (put)
```javascript
const update = async function (req, res) {
  try {
    await Element.update(req.body, { where: { id: req.params.elementId } })
    const updatedElement = await Element.findByPk(req.params.elementId)
    res.json(updatedRestaurant)
  } catch (err) {
    res.status(500).send(err)
  }
}
```

metodo generico para el patch (patch, actualizar 1 propiedad)
```javascript
const nombre = async function (req, res) {
  try {
    const elem = await Elemento.findByPk(req.params.orderId)
    elem.propiedad = nuevo_valor
    const updatedElem = await elem.save()
    res.json(updatedElem)
  } catch (err) {
    res.status(500).send(err)
  }
}
```

destroy (delete)
```javascript
const destroy = async function (req, res) {
  try {
    const result = await Elemento.destroy({ where: { id: req.params.elemtnoId } })
    let message = ''
    if (result === 1) {
      message = 'Successfully deleted element id.' + req.params.elementoId
    } else {
      message = 'Could not delete element.'
    }
    res.json(message)
  } catch (err) {
    res.status(500).send(err)
  }
}
```

## Validation
![alt text](image-1.png)
Ejemplo para cada tipo de propiedad
```javascript
check('name').exists().isString().isLength({ min: 1, max: 255 }).trim() //para strings
check('description').optional({ nullable: true, checkFalsy: true }).isString().trim() //strings opcionales
check('val').exists().isInt({ min: 0, max: 5 }).toInt() //lo mismo para floats
check('url').optional({ nullable: true, checkFalsy: true }).isString().isURL().trim()
check('email').optional({ nullable: true, checkFalsy: true }).isString().isEmail().trim()
check('heroImage').custom((value, { req }) => {
    return checkFileIsImage(req, 'heroImage')
  }).withMessage('Please upload an image with format (jpeg, png).'),
check('heroImage').custom((value, { req }) => {
    return checkFileMaxSize(req, 'heroImage', maxFileSize)
  }).withMessage('Maximum file size of ' + maxFileSize / 1000000 + 'MB') //se añaden los 2, añadir maxFileSize fuera del metodo
check('tabla2Id').exists().isInt({ min: 1 }).toInt() // para las fk 
check('userId').not().exists() // las userId se manejan desde el routing

```
Se pone lo mismo en el create y el update

## Middlewares
Ejemplos: (hecho con ia)
Aquí tienes 5 plantillas adicionales para middlewares que cubren otros casos muy típicos en exámenes de extensión de backend (tipo DeliverUS):

Optimizing tool selection...¡Claro! Basándome en la estructura de tu proyecto (DeliverUS-Backend) que utiliza Express.js y Sequelize, los exámenes de este tipo suelen pedir middlewares para validar reglas de negocio, permisos o estados antes de que la petición llegue al controlador.

Aquí tienes plantillas de los casos de uso más comunes que te pueden pedir en un examen para extender la funcionalidad:

### 1. Plantilla: Comprobar que una entidad referenciada existe (Evitar 404/500 posterior)
Se usa cuando la petición recibe un ID (por `req.body` o `req.params`) y necesitas asegurar que existe en la base de datos antes de hacer nada.

```javascript
import { Entity } from '../models/models.js' // Cambiar 'Entity' por el modelo real

const checkEntityExists = async (req, res, next) => {
  try {
    // Si viene por body: req.body.entityId. Si viene por params: req.params.entityId
    const entityId = req.params.entityId ?? req.body.entityId
    
    const entity = await Entity.findByPk(entityId)
    
    if (entity) {
      return next() // Todo correcto, pasamos al siguiente middleware/controlador
    } else {
      return res.status(404).send('La entidad solicitada no existe')
    }
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 2. Plantilla: Comprobar la propiedad (Ownership)
Se usa para comprobar que el usuario autenticado (`req.user.id`) es el dueño de la entidad que intenta modificar o eliminar.

```javascript
import { Entity } from '../models/models.js'

const checkEntityOwnership = async (req, res, next) => {
  try {
    const entity = await Entity.findByPk(req.params.entityId)
    
    // Asumiendo que la entidad tiene un campo userId
    if (req.user.id === entity.userId) {
      return next()
    } else {
      return res.status(403).send('Not enough privileges. This entity does not belong to you')
    }
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```
*Nota: Si la entidad no tiene `userId` directamente, tendrás que usar `include` en el `findByPk` para traer la tabla relacionada que sí lo tiene (como pasa con Orders -> Restaurant).*

### 3. Plantilla: Comprobar el estado de una entidad (Reglas de Negocio)
Muy común en exámenes: "No se puede [acción] si el pedido/restaurante/producto ya está en estado [X]".

```javascript
import { Entity } from '../models/models.js'

const checkEntityStatusForAction = async (req, res, next) => {
  try {
    const entity = await Entity.findByPk(req.params.entityId)
    
    // Condición de negocio. Ej: !entity.startedAt o entity.status === 'pending'
    const canPerformAction = /* tu condición aquí, ej: */ entity.status === 'activo'
    
    if (canPerformAction) {
      return next()
    } else {
      // 409 Conflict es el código estándar cuando no se cumple una regla de negocio de estado
      return res.status(409).send('La acción no se puede realizar por el estado de la entidad')
    }
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 4. Plantilla: Comprobar que una entidad NO tiene hijos o relaciones (Pre-condición de borrado)
Normalmente te lo pedirán para un "No se puede borrar un restaurante si tiene pedidos" o "No se puede borrar un producto si pertenece a un pedido en curso".

```javascript
import { Entity, ChildEntity } from '../models/models.js'

const checkEntityHasNoChildren = async (req, res, next) => {
  try {
    // Es más eficiente usar count() que traer todos los registros
    const numberOfChildren = await ChildEntity.count({
      where: { parentId: req.params.entityId } // Cambiar 'parentId' por la Foreign Key real
    })
    
    if (numberOfChildren === 0) {
      return next()
    } else {
      return res.status(409).send('Cannot delete/modify this entity because it has associated records.')
    }
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 5. Plantilla: Validar sumatorio o límites (Ej. Presupuesto, Máximos)
Si te piden "Un pedido no puede exceder los 100€" o "Un restaurante no puede tener más de 10 productos destacados".

```javascript
import { ChildEntity } from '../models/models.js'

const checkEntityLimitNotExceeded = async (req, res, next) => {
  try {
    const parentId = req.body.parentId // Ej: req.body.restaurantId
    
    const count = await ChildEntity.count({
      where: { parentId: parentId, isFeatured: true } // Las condiciones que apliquen
    })
    
    // Constante o regla de negocio
    const MAX_ALLOWED = 10
    
    if (count < MAX_ALLOWED) {
      return next()
    } else {
      return res.status(409).send('Se ha alcanzado el límite máximo permitido')
    }
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 6. Plantilla: Comprobar la unicidad (Evitar duplicados)
Muy típico cuando te piden que un usuario solo pueda "valorar" una vez un restaurante, que un producto no pueda tener el mismo nombre que otro en el mismo restaurante, etc.

```javascript
import { Entity } from '../models/models.js'

const checkEntityIsUnique = async (req, res, next) => {
  try {
    const existingEntity = await Entity.findOne({
      where: { 
        userId: req.user.id, // Ej: comprobar que el usuario...
        restaurantId: req.body.restaurantId // ...no tiene ya una reseña para este restaurante
      }
    })
    
    // Si NO existe, está bien y permitimos la acción
    if (!existingEntity) {
      return next()
    } else {
      // 409 Conflict si ya existía y rompe la regla de unicidad
      return res.status(409).send('Esta acción ya ha sido realizada previamente (duplicado)')
    }
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 7. Plantilla: Comprobar el rol secundario / Tipo de usuario
Aunque ya tienes `isLoggedIn`, a veces en los exámenes añaden un tercer tipo de usuario (ej. 'admin' o 'rider') o una condición estricta sobre el rol de quien hace la petición.

```javascript
const checkSpecificUserRole = (req, res, next) => {
  try {
    // req.user ya está disponible si el middleware AuthMiddleware.isLoggedIn se ejecutó antes
    const requiredRole = 'admin' // o 'rider', etc.
    
    if (req.user && req.user.userType === requiredRole) {
      return next()
    } else {
      // 403 Forbidden porque sabemos quién es, pero no tiene nivel de acceso
      return res.status(403).send('Not enough privileges. Allowed only for ' + requiredRole)
    }
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 8. Plantilla: Validación basada en Tiempo/Fechas
Frecuente en reglas de negocio temporales "No se puede cancelar un pedido si han pasado más de X minutos" o "Solo se pueden editar promociones si la fecha de inicio es en el futuro".

```javascript
import { Entity } from '../models/models.js'

const checkTimeLimitConstraint = async (req, res, next) => {
  try {
    const entity = await Entity.findByPk(req.params.entityId)
    
    const now = new Date()
    // Supongamos que comprobamos si la fecha 'startedAt' fue hace más de 10 minutos
    // 10 minutos * 60 segundos * 1000 milisegundos
    const diezMinutos = 10 * 60 * 1000 
    
    const timeDifference = now.getTime() - entity.startedAt.getTime()
    
    if (timeDifference < diezMinutos) {
      return next() // Aún está a tiempo
    } else {
      return res.status(409).send('El límite de tiempo para esta acción ha expirado')
    }
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 9. Plantilla: Comprobar condición de una Entidad Padre (Nested Validation)
Este caso se da cuando intentamos interactuar con un elemento (ej. crear producto en un pedido) pero la entidad relacionada tiene que cumplir una condición (ej. "No puedes pedir productos de un restaurante cerrado").

```javascript
import { ParentObject } from '../models/models.js'

const checkParentEntityCondition = async (req, res, next) => {
  try {
    // Si estamos creando, el ID del padre suele venir en req.body
    const parentId = req.body.restaurantId 
    
    const parent = await ParentObject.findByPk(parentId)
    
    // Validamos algo del padre. Ej. ¿Está el restaurante offline?
    const conditionMet = parent.status === 'online' // o parent.isOpen

    if (conditionMet) {
      return next()
    } else {
      return res.status(409).send('La entidad principal (restaurante) no está disponible en este momento')
    }
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```

### 10. Plantilla: Restricción de Modificación Constante (Inmutabilidad parcial)
Se pide cuando un registro general se actualiza (ej. modificas un Pedido o Restaurante), pero hay un campo particular que NO SE DEBE permitir cambiar si se cumple alguna condición.

```javascript
import { Entity } from '../models/models.js'

const preventSpecificFieldUpdate = async (req, res, next) => {
  try {
    const entity = await Entity.findByPk(req.params.entityId)
    
    // Si la entidad ya está en un estado concreto (ej. ya en reparto)
    // El usuario NO puede cambiar su dirección
    if (entity.state !== 'pending' && req.body.address) {
       return res.status(409).send('No puedes modificar la dirección una vez el pedido está en proceso')
    }
    
    // Si no viene el campo protegido en el body, o la entidad está en estado pending, pasa de largo
    return next()
  } catch (err) {
    return res.status(500).send(err.message)
  }
}
```
### Consejos para el examen:
1. **Atento a si usas `req.params` (viene en la URL) o `req.body` (viene en el JSON de la petición).**
2. **Siempre incluye el bloque `try/catch`**. Si una base de datos falla y no hay catch, el servidor de Node se colgará y fallarán los tests.
3. El orden de los `return` es vital. Asegúrate de hacer `return next()` y `return res.status(...).send(...)` para que no siga ejecutando código por debajo. 
4. Los códigos de HTTP más usados pidiendo por estas aserciones son: `403` (Prohibido/Permisos), `404` (No Encontrado), `409` (Conflicto / Regla de negocio no se cumple).



<sub>*La información proporcionada es de carácter meramente informativo, no constituye asesoramiento profesional ni específico para ninguna situación particular, y su uso, interpretación o aplicación es bajo la exclusiva responsabilidad del receptor, quien debe verificar independientemente su pertinencia y exactitud antes de tomar cualquier decisión basada en ella.</sub>