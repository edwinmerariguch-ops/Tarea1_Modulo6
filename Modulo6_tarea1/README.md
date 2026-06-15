# 📚 Primer API REST con Express.js

API REST para la administración de estudiantes, construida con **Node.js** y **Express.js**. Los datos se almacenan en un array de JavaScript (hardcoded), sin base de datos.

---

## 🚀 Cómo ejecutar el proyecto

### 1. el repositorio
```bash
git https://github.com/edwinmerariguch-ops/Tarea1_Modulo6.git

cd students-api
```

### 2. Instalar dependencias
```bash
npm install
```

### 3. Iniciar el servidor
```bash
npm start
```

El servidor quedará disponible en: `http://localhost:3000`

> 💡 Para desarrollo con recarga automática: `npm run dev` (requiere nodemon)

---

## 📋 Endpoints disponibles

| Método | Endpoint              | Descripción                       | Código de éxito |
|--------|-----------------------|-----------------------------------|-----------------|
| GET    | `/estudiantes`        | Obtener todos los estudiantes     | 200             |
| GET    | `/estudiantes/:id`    | Obtener un estudiante por su ID   | 200             |
| POST   | `/estudiantes`        | Agregar un nuevo estudiante       | 201             |
| PUT    | `/estudiantes/:id`    | Actualizar un estudiante existente| 200             |
| DELETE | `/estudiantes/:id`    | Eliminar un estudiante            | 200             |

---

## 🔧 Ejemplos de uso

### GET — Todos los estudiantes
```http
GET http://localhost:3000/estudiantes
```

### GET — Estudiante por ID
```http
GET http://localhost:3000/estudiantes/1
```

### POST — Crear estudiante
```http
POST http://localhost:3000/estudiantes
Content-Type: application/json

{
  "nombre": "Ana Pérez",
  "correo": "ana.perez@email.com",
  "nota": 8.0
}
```

### PUT — Actualizar estudiante
```http
PUT http://localhost:3000/estudiantes/1
Content-Type: application/json

{
  "nombre": "Alejandro García Ruiz",
  "correo": "alejandro.garcia@email.com",
  "nota": 9.0
}
```

### DELETE — Eliminar estudiante
```http
DELETE http://localhost:3000/estudiantes/1
```

---

## ⚠️ Nota importante

Los datos **no persisten** entre reinicios del servidor. Cada vez que se ejecuta `npm start`, el array de estudiantes vuelve a su estado inicial. Esto es intencional: el objetivo es practicar el flujo de petición-respuesta HTTP antes de conectar una base de datos.

---

## 🛠️ Tecnologías

- [Node.js](https://nodejs.org/)
- [Express.js](https://expressjs.com/)
