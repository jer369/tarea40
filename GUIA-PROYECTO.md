# Guía del Proyecto Final - Node Base Diplomado

## Estructura del Proyecto

```
node-base-diplomado/
├── .env                          ← Variables de entorno (NO subir a GitHub)
├── .env.sample                   ← Plantilla para otros desarrolladores
├── .gitignore                    ← Ignora node_modules y .env
├── package.json                  ← Dependencias y scripts
└── src/
    ├── index.js                  ← Punto de entrada (main + listen)
    ├── app.js                    ← Configuración Express + Morgan + Rutas
    ├── config/
    │   └── index.js              ← Variables de entorno centralizadas (dotenv)
    ├── logs/
    │   └── logger.js             ← Logger con Pino + pino-pretty
    ├── database/
    │   └── connection.js         ← Conexión Sequelize a PostgreSQL (Supabase)
    ├── models/
    │   ├── User.js               ← Modelo de usuario (id, username, password, status)
    │   └── Task.js               ← Modelo de tarea (id, name, done, userId)
    ├── middlewares/
    │   └── authMiddleware.js     ← Verificación de token JWT
    ├── controllers/
    │   ├── authController.js     ← Login (bcrypt + JWT)
    │   ├── userController.js     ← CRUD usuarios + paginación
    │   └── taskController.js     ← CRUD tareas
    └── routes/
        ├── authRoutes.js         ← POST /api/login
        ├── userRoutes.js         ← Todas las rutas de usuarios
        └── taskRoutes.js         ← Todas las rutas de tareas
```

## Endpoints Implementados (12 en total)

### Auth (1)
| Método | Ruta | Descripción | Auth |
|--------|------|-------------|------|
| POST | /api/login | Login, devuelve JWT | No |

### Users (7)
| Método | Ruta | Descripción | Auth |
|--------|------|-------------|------|
| GET | /api/users | Listar todos | No |
| POST | /api/users | Crear usuario | No |
| GET | /api/users/:id | Obtener por ID | Sí |
| PUT | /api/users/:id | Actualizar completo | Sí |
| PATCH | /api/users/:id | Actualizar status | Sí |
| DELETE | /api/users/:id | Eliminar | Sí |
| GET | /api/users/:id/tasks | Usuario con tareas | No |
| GET | /api/users/list/pagination | **Paginación (30 pts)** | No |

### Tasks (6)
| Método | Ruta | Descripción | Auth |
|--------|------|-------------|------|
| GET | /api/tasks | Listar del usuario auth | Sí |
| POST | /api/tasks | Crear tarea | Sí |
| GET | /api/tasks/:id | Obtener por ID | Sí |
| PUT | /api/tasks/:id | Actualizar completa | Sí |
| PATCH | /api/tasks/:id | Marcar done | Sí |
| DELETE | /api/tasks/:id | Eliminar | Sí |

## Paso a Paso para Ponerlo a Funcionar

### 1. Configurar Supabase

1. Ve a [supabase.com](https://supabase.com) y crea un proyecto (o usa uno existente)
2. En **Settings → Database**, busca la sección **Connection parameters**
3. Copia: Host, Port (5432), Database name (postgres), User (postgres), Password

### 2. Configurar el .env

Edita el archivo `.env` con tus datos de Supabase:

```env
PORT=3000
DB_HOST=db.XXXXXX.supabase.co
DB_PORT=5432
DB_NAME=postgres
DB_USER=postgres
DB_PASSWORD=tu-password-de-supabase
JWT_SECRET=mi_clave_secreta_diplomado_2026
```

### 3. Instalar dependencias y ejecutar

```bash
npm install
npm run start:dev
```

Si todo está bien, verás:
```
[dd-mm-yyyy HH:MM:ss] INFO: Conexión a la base de datos establecida correctamente
[dd-mm-yyyy HH:MM:ss] INFO: Modelos sincronizados con la base de datos
[dd-mm-yyyy HH:MM:ss] INFO: Server on port 3000
```

Sequelize creará automáticamente las tablas Users y Tasks en tu Supabase.

### 4. Probar con Postman o Thunder Client

**Crear un usuario:**
```
POST http://localhost:3000/api/users
Body (JSON): { "username": "freddy", "password": "123456" }
```

**Login:**
```
POST http://localhost:3000/api/login
Body (JSON): { "username": "freddy", "password": "123456" }
→ Respuesta: { "token": "eyJhbG..." }
```

**Usar endpoints protegidos:**
```
GET http://localhost:3000/api/users/1
Header: Authorization: Bearer eyJhbG...
```

**Probar paginación (los 30 pts):**
```
GET http://localhost:3000/api/users/list/pagination?page=1&limit=5&search=fre&orderBy=username&orderDir=ASC
```

## Explicación del Endpoint de Paginación (30 pts)

Este es el endpoint que debías investigar. La clave está en `userController.js`, función `getUsersPagination`:

- **page y limit**: Se usan para calcular el `offset`. Si estás en la página 2 con límite 5, el offset es `(2-1)*5 = 5`, es decir, salta los primeros 5 registros.
- **search**: Usa el operador `Op.iLike` de Sequelize, que traduce a `ILIKE` en PostgreSQL. Busca coincidencias parciales sin importar mayúsculas/minúsculas.
- **orderBy y orderDir**: Se pasan directamente al `order` de Sequelize como `[["username", "DESC"]]`.
- **Respuesta**: Devuelve `total` (registros totales), `page` (página actual), `pages` (total de páginas calculado con `Math.ceil(total / limit)`) y `data` (los registros).

## Cómo Hacer el Fork y Entregar

1. Ve a https://github.com/ctrigo10/node-base-diplomado
2. Click en **Fork** (arriba a la derecha)
3. Clona TU fork: `git clone https://github.com/TU-USUARIO/node-base-diplomado.git`
4. Reemplaza los archivos del repo con los de este proyecto
5. Haz commit y push:
   ```bash
   git add .
   git commit -m "Proyecto final completo"
   git push origin main
   ```
6. Entrega el link de tu fork

## Dependencias del Proyecto

| Paquete | Para qué sirve |
|---------|----------------|
| express | Framework web para Node.js |
| morgan | Middleware para logs de peticiones HTTP |
| pino | Logger rápido para Node.js |
| pino-pretty | Formato bonito para los logs de Pino |
| dotenv | Carga variables de entorno desde .env |
| sequelize | ORM para bases de datos (maneja SQL por ti) |
| pg / pg-hstore | Driver de PostgreSQL para Sequelize |
| bcrypt | Hasheo de passwords (nunca guardar en texto plano) |
| jsonwebtoken | Generación y verificación de tokens JWT |
