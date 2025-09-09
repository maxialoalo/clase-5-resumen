# clase-5-resumen

## 🕒 Asincronía

La **asincronía** en JavaScript permite ejecutar tareas que toman tiempo sin bloquear el resto del programa.

Ejemplo cotidiano: **lavar el auto**

* Contratas una persona para que te lave el auto.
* Cuando termina, te avisa tocando el timbre.

### 🔹 Funciones de callback

Una **función callback** es aquella que se pasa como parámetro a otra función y se ejecuta cuando termina una tarea.

Ejemplo con `setTimeout`:

```js
function avisameCuandoTermine() {
  console.log("El auto terminó de lavar");
}

setTimeout(avisameCuandoTermine, 3000); // avisa después de 3 segundos
```

> ⚠️ `setTimeout` sirve para ejecutar callbacks luego de que pasen los milisegundos que configures.

---

## 💡 Promesas

Una **promesa** representa un resultado que **no está disponible inmediatamente** pero que se resolverá en el futuro:

* ✅ `resolve`: se cumplió correctamente.
* ❌ `reject`: ocurrió un error.

### Sintaxis básica

```js
const verificarMayoriaDeEdad = (edad) => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (edad >= 18) {
        resolve(`La edad ${edad} cumple con el criterio de mayor de edad`);
      } else {
        reject(`La edad ${edad} NO cumple con el criterio de mayor de edad`);
      }
    }, 2500);
  });
};
```

### Usando la promesa

```js
verificarMayoriaDeEdad(25)
  .then((data) => console.log(data))    // captura resolve
  .catch((err) => console.error(err))   // captura reject
  .finally(() => console.log("Terminó la promesa"));
```

> 💡 Una promesa comienza en **pendiente** y termina en **resuelta** o **rechazada**.
> 🔗 Las promesas se pueden **encadenar**, ejecutando varias una detrás de otra.

---

## ⚡ Async / Await

Las funciones marcadas con `async` devuelven promesas, y `await` espera que la promesa se resuelva:

```js
async function ejemploAsync() {
  const resultado = await verificarMayoriaDeEdad(25);
  console.log(resultado);
}
```

> Esto permite escribir código asincrónico **como si fuera síncrono**, facilitando la lectura y el manejo de errores.

---

## 🐘 Sequelize (ORM)

Sequelize es un **ORM (Object Relational Mapper)** que permite interactuar con bases de datos relacionales usando objetos de JavaScript.

### Instalación

```bash
npm i sequelize          # dependencia productiva
npm i -D sequelize-cli   # CLI para generar estructura
npm i sqlite3            # motor de base de datos para pruebas
```

### Inicializar proyecto Sequelize

```bash
npx sequelize-cli init
```

Esto crea las carpetas:

```
config/   models/   migrations/   seeders/
```

### Configuración (config/config.json)

```json
{
  "development": {
    "dialect": "sqlite",
    "storage": "datos/db.sqlite"
  },
  "test": {},
  "production": {}
}
```

---

## 🗂 Estructura de models

`models/index.js`:

* Lee la configuración del archivo `config.json`.
* Establece la conexión con la base de datos.
* Carga automáticamente todos los modelos presentes en la carpeta `models`.

### Crear un modelo

```bash
npx sequelize-cli model:generate --name Serie --attributes nombre:string,temporadas:number
```

> ⚠️ Si usás espacios en los atributos, poner comillas dobles.

### Ajustes del modelo

```js
module.exports = (sequelize, DataTypes) => {
  const Serie = sequelize.define('Serie', {
    nombre: DataTypes.STRING,
    temporadas: DataTypes.INTEGER
  }, {
    timestamps: false  // elimina createdAt y updatedAt
  });

  return Serie;
};
```

---

## 🚀 Levantar la aplicación

```js
const { sequelize } = require('./db/models/index');
const express = require('express');
const app = express();

app.use(express.json());

app.listen(3000, async (err) => {
  if (err) console.error(err.message);
  else {
    console.log('API iniciada en el puerto 3000');
    await sequelize.sync({ force: true }); // regenera las tablas
  }
});
```

> ⚠️ `force: true` elimina y vuelve a crear las tablas. Se usa solo cuando necesites resetear la base.

---

## 📝 Ejemplos de endpoints con Sequelize

### Obtener serie por ID

```js
app.get('/series/:id', async (req, res) => {
  const { id } = req.params;
  const record = await Serie.findByPk(id);

  if (record) res.status(200).json(record);
  else res.status(404).json({ mensaje: `La serie con id ${id} no se ha encontrado` });
});
```

### Eliminar serie por ID

```js
app.delete('/series/:id', async (req, res) => {
  const { id } = req.params;
  const record = await Serie.findByPk(id);

  if (record) {
    await record.destroy();
    res.status(200).json({ mensaje: 'Serie eliminada correctamente' });
  } else {
    res.status(404).json({ mensaje: 'Serie no encontrada' });
  }
});
```

---

## 🔑 Conceptos clave

* ⏳ Asincronía: ejecutar tareas sin bloquear el hilo principal.
* 🔄 Callback: función que se llama cuando termina una tarea.
* 💎 Promesa: resultado futuro de una tarea.
* ⚡ Async / Await: escribir asincronía de forma más legible.
* 🐘 Sequelize: ORM que mapea objetos JS a tablas de base de datos.
* 🧱 force: true → reinicia tablas en la base de datos (usar con cuidado).

---

