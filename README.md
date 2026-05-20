# CRUD JSON Server

API REST falsa creada con JSON Server para practicar operaciones CRUD usando Postman.

---

## Caracteristicas

- CRUD completo
- API REST simulada
- Rutas personalizadas
- Base de datos JSON
- Pruebas con Postman
- Estructura organizada

---

## Estructura del proyecto

```bash
crud-json-server/
|
+-- data/
|   +-- db.json
|
+-- routes/
|   +-- routes.json
|
+-- node_modules/
+-- .gitignore
+-- package.json
+-- package-lock.json
+-- README.md
```

---

## Tecnologias utilizadas

- Node.js
- JSON Server
- Postman

---

## Instalacion

### 1. Clonar repositorio

```bash
git clone https://github.com/danieldev-761/json_web_server.git
```

### 2. Entrar al proyecto

```bash
cd json_web_server
```

### 3. Instalar dependencias

```bash
npm install
```

### 4. Instalar JSON Server (version estable)

```bash
npm install json-server@0.17.4
```

---

## Ejecutar servidor

```bash
npm start
```

El servidor iniciara en:

```
http://localhost:3000
```

---

## Endpoints disponibles

| Metodo | Endpoint             | Descripcion              |
|--------|----------------------|--------------------------|
| GET    | /api/usuarios        | Obtener usuarios         |
| POST   | /api/usuarios        | Crear usuario            |
| PUT    | /api/usuarios/:id    | Actualizar usuario       |
| PATCH  | /api/usuarios/:id    | Actualizar parcialmente  |
| DELETE | /api/usuarios/:id    | Eliminar usuario         |

---

## Recursos disponibles

- Usuarios: `http://localhost:3000/api/usuarios`
- Productos: `http://localhost:3000/api/productos`
- Pedidos: `http://localhost:3000/api/pedidos`

---

## Ejemplos de pruebas en Postman

### GET

```
GET http://localhost:3000/api/usuarios
```

### POST

```
POST http://localhost:3000/api/usuarios
```

Body:

```json
{
  "nombre": "Carlos",
  "correo": "carlos@email.com"
}
```

### PUT

```
PUT http://localhost:3000/api/usuarios/1
```

Body:

```json
{
  "id": 1,
  "nombre": "Daniel Actualizado",
  "correo": "nuevo@email.com"
}
```

### PATCH

```
PATCH http://localhost:3000/api/usuarios/1
```

Body:

```json
{
  "nombre": "Nombre Parcial"
}
```

### DELETE

```
DELETE http://localhost:3000/api/usuarios/1
```

---

## Base de datos

La informacion se almacena en:

```
data/db.json
```

---

## Rutas personalizadas

Configuradas en:

```
routes/routes.json
```

Ejemplo:

```json
{
  "/api/usuarios": "/usuarios",
  "/api/productos": "/productos",
  "/api/pedidos": "/pedidos"
}
```

---

## Autor

Daniel Echeverria - Coder Riwi

---

## Licencia

Este proyecto esta bajo la licencia ISC.