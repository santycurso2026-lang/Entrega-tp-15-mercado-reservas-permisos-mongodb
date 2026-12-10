# TP-15 Reservas de Salas — Permisos, Relaciones y Formularios Seguros



Aplicación web y API REST desarrolladas con Node.js, Express, MongoDB (Mongoose) y EJS para la gestión de reservas de salas. Amplía el sistema de autenticación y sesiones con control de propiedad por recurso, lectura privada de la cuenta creadora mediante referencias, protección CSRF en formularios y peticiones de escritura, limitación de intentos de ingreso y cabeceras HTTP de seguridad.



---



## Tecnologías utilizadas


- Entorno y servidor: Node.js (CommonJS), Express


- Base de datos y ODM: MongoDB Atlas Free, Mongoose


- Motor de vistas: EJS con express-ejs-layouts


- Autenticación y sesiones: express-session, connect-mongo, bcryptjs


- Seguridad: node:crypto (tokens CSRF y comparación en tiempo constante), helmet, express-rate-limit


- Calidad de código: ESLint, Prettier (npm run check)



---



## Requisitos previos


- Node.js >= 22.13.0


- Una cuenta y clúster activo en MongoDB Atlas (capa gratuita)


- Postman (opcional, para ejecutar la secuencia de pruebas de la API)



---



## Instalación y configuración


1. Clonar el repositorio e ingresar a la carpeta del proyecto: git clone <URL_DEL_REPOSITORIO> y cd <NOMBRE_DE_LA_CARPETA>


2. Instalar dependencias: npm install
{

  "name": "tp15-sistema-reservas-permisos-mongodb",

  "version": "1.0.0",

  "private": true,

  "type": "commonjs",

  "engines": {

    "node": ">=22.13.0"

  },

  "description": "Aplicación web refactorizada para consultar y reservar salas de estudio",

  "main": "src/index.js",

  "scripts": {

    "start": "node --watch --env-file=.env src/index.js",

    "start:local": "node --env-file=.env src/index.js",

    "listar": "node --env-file=.env scripts/listar-reservas.js",

    "validar": "node --env-file=.env scripts/validar-reservas.js",

    "crear": "node --env-file=.env scripts/crear-reservas.js",

    "comprobardb": "node --env-file=.env scripts/comprobar-conexion.js",

    "format": "prettier --write src",

    "format:check": "prettier --check src",

    "lint": "eslint src scripts",

    "check": "node --check src/index.js && node --check src/archivos.js && npm run format:check && npm run lint",

    "comprobar": "node --check src/modelos/reservas.js",

    "comprobarServicio": "node --check src/servicios/reservas-mongo.js",

    "validarReserva": "node scripts/validar-reservas.js"

  },

  "keywords": [],

  "author": "Santiago Orellana",

  "license": "ISC",

  "dependencies": {

    "bcryptjs": "3.0.3",

    "connect-mongo": "5.1.0",

    "dotenv": "^18.0.9",

    "ejs": "^3.1.10",

    "express": "^5.3.0",

    "express-ejs-layouts": "^2.5.1",

    "express-rate-limit": "8.7.5",

    "express-session": "1.18.2",

    "helmet": "8.3.0",

    "install": "0.13.0",

    "mongoose": "^9.11.4",

    "morgan": "^1.12.1"

  },

  "devDependencies": {

    "@eslint/js": "^10.0.1",

    "eslint": "^10.11.0",

    "prettier": "^3.9.9"

  }

}




3. Configurar variables de entorno: Crear un archivo .env en la raíz del proyecto a partir de .env.example:


PORT=3000


NODE_ENV=development


MONGODB_URI=mongodb+srv://Santi:123456aasd@HOST/reservas_salas_u15?retryWrites=true&w=majority


SESSION_SECRET=21568c67f18a222d5740bbd0121b211a5f050f29bc2ae8bca890dff845782daad9



- MONGODB_URI: Cadena de conexión hacia MongoDB Atlas apuntando a la base reservas_salas_u15.


- SESSION_SECRET: Clave secreta para firmar las cookies de sesión. Generar un valor aleatorio seguro ejecutando: node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
Ejemplo ficticio
caso 2A
{
    "usuario": {
    "id":   "6b147d320b4265d9af7ad61c",
        
        "email": "ana@ejemplo.com"
    }
}


{6b156b29ad0ab5a0530b316d
    "id": "",
    "estudiante": "Ana López",
    "email": "ana@ejemplo.com",
    "sala": "Sala Norte",
    "fecha": "2026-12-10",
    "turno": "Mañana",
    "personas": 3,
    "estado": "pendiente",
    "propietario": "6b147d320b4265d9af7ad61c"
}

{
    "csrfToken": "c2715a60922e078eceb8f854f39e2296f52d34a1a82d2d2b31ac4e025097a981"
}

## Ejecución local


- Iniciar el servidor en entorno local (cargando .env): npm run start:local


- Iniciar en modo estándar: npm start

> tp15-sistema-reservas-permisos-mongodb@1.0.0 start
> node --watch --env-file=.env src/index.js

Aplicación disponible en http://localhost:3000

GET / 200 363.067 ms - 1028
[BIB-0001] GET /  200  438.83 ms
GET /css/estilos.css 304 1.926 ms - -
[BIB-0002] GET /css/estilos.css  304  2.60 ms


- Verificar formato y reglas de linting: npm run check
> tp15-sistema-reservas-permisos-mongodb@1.0.0 check
> node --check src/index.js && node --check src/archivos.js && npm run format:check && npm run lint


> tp15-sistema-reservas-permisos-mongodb@1.0.0 format:check
> prettier --check src

Checking formatting...
All matched files use Prettier code style!

> tp15-sistema-reservas-permisos-mongodb@1.0.0 lint
> eslint src scripts



- La aplicación queda disponible en http://localhost:3000 (vistas web en /reservas y /auth, API REST en /api/reservas y /api/auth).

GET /img/favicon.png 200 40.218 ms - 1332764
[BIB-0003] GET /img/favicon.png  200  50.64 ms
GET /css/estilos.css 304 0.957 ms - -
[BIB-0005] GET /css/estilos.css  304  1.50 ms
GET /auth/login 200 170.953 ms - 1531
[BIB-0004] GET /auth/login  200  322.21 ms
POST /auth/login 303 992.865 ms - 107
[BIB-0006] POST /auth/login  303  1138.20 ms
GET /css/estilos.css 304 1.191 ms - -
[BIB-0008] GET /css/estilos.css  304  2.29 ms
GET /reservas 200 412.620 ms - 3168
[BIB-0007] GET /reservas  200  536.10 ms


## Base de datos y manejo de registros previos

GET / 200 84.539 ms - 1274
[BIB-0001] GET /  200  162.84 ms
GET /img/favicon.png 200 1.899 ms - 1332764
[BIB-0003] GET /img/favicon.png  200  10.98 ms
GET /css/estilos.css 304 0.717 ms - -
[BIB-0005] GET /css/estilos.css  304  1.36 ms
GET /reservas 200 237.456 ms - 3168
[BIB-0004] GET /reservas  200  295.61 ms
GET /css/estilos.css 304 0.700 ms - -
[BIB-0007] GET /css/estilos.css  304  1.45 ms
GET /reservas?q=&sala=&orden=estudiante&limite=2&pagina=2 200 296.973 ms - 3264
[BIB-0006] GET /reservas?q=&sala=&orden=estudiante&limite=2&pagina=2  200  367.86 ms
GET /css/estilos.css 304 0.479 ms - -
[BIB-0009] GET /css/estilos.css  304  0.99 ms
GET /reservas?q=&sala=&orden=estudiante&limite=2&pagina=3 200 262.927 ms - 2913
[BIB-0008] GET /reservas?q=&sala=&orden=estudiante&limite=2&pagina=3  200  345.46 ms

"datos": 
        {
            "id": "6b1577a925a42f0998527a03",
            "estudiante": "Bruno Suares",
            "email": "Bruno@example.com",
            "sala": "Sala Norte",
            "fecha": "2026-12-10",
            "turno": "Mañana",
            "personas": 3,
            "estado": "pendiente",
            "propietario": null
        }


- Base utilizada: reservas_salas_u15 en MongoDB Atlas.

PS C:\Users\Silvina\Documents\Desarrollo Back End con Node_Cohorte06\Unidad15\tp-15-mercado-reservas-permisos-mongodb> node --env-file=.env scripts/comprobar-conexion.js
Conexión con MongoDB establecida.
PS C:\Users\Silvina\Documents\Desarrollo Back End con Node_Cohorte06\Unidad15\tp-15-mercado-reservas-permisos-mongodb> 

{
  _id: ObjectId('6b1843fe6308cc50ff90ac11'),
  estudiante: 'ana flores',
  email: 'ana@ejemplo.com',
  sala: 'Sala Norte',
  fecha: '2026-12-26',
  turno: 'Tarde',
  personas: NumberInt('3'),
  estado: 'pendiente',
  propietario: ObjectId('6b147d320b4265d9af7ad61c'),
  __v: NumberInt('0')
}


- Registros antiguos sin propietario: Si existen documentos previos sin el campo propietario, siguen siendo visibles en las consultas públicas (GET), pero no se asignan automáticamente a ninguna cuenta activa y cualquier intento de modificación o eliminación sobre ellos responde con 403. Para las pruebas de escritura se utilizan registros nuevos creados por al menos dos cuentas ficticias distintas.



## Regla de propiedad compartida


La autorización se aplica de forma centralizada en la capa de servicio para garantizar el mismo criterio tanto en la aplicación web como en la API REST:

[BIB-0018] POST /api/auth/login  403  118.36 ms
POST /api/auth/csrf 403 57.216 ms - 86
[BIB-0019] POST /api/auth/csrf  403  126.14 ms
GET /api/auth/csrf 200 56.634 ms - 80
[BIB-0020] GET /api/auth/csrf  200  114.82 ms
POST /api/auth/login 401 468.984 ms - 44
[BIB-0021] POST /api/auth/login  401  547.40 ms
POST /api/auth/login 200 645.188 ms - 73
[BIB-0022] POST /api/auth/login  200  702.57 ms

- Alta (POST): El modelo Reserva exige el campo propietario (ObjectId con referencia a Usuario, obligatorio e inmutable). El servidor asigna req.session.usuario.id desde la sesión autenticada; nunca acepta un propietario enviado por el cliente.


Método / endpoint: POST /api/reservas (con cookie de sesión y cabecera X-CSRF-Token renovada tras el login).
Cuenta utilizada: cuenta de Bruno (200 en login previo).
Estado esperado vs. obtenido: esperado 201 / obtenido 201
Verificación: guardar el id de la reserva creada y confirmar que el campo propietario coincide con el id de la sesión de Bruno (y no con un dato enviado por el cliente)
### Ejemplo de registro de consola (alta de reserva en API)

Secuencia observada durante las pruebas en Postman con sesión activa y cabecera `X-CSRF-Token` renovada tras el login:

```ejemplo registrado por consola
POST /api/auth/csrf 404 75.862 ms - 31
[BIB-0033] POST /api/auth/csrf  404  134.82 ms
POST /api/auth/login 200 568.702 ms - 73
[BIB-0034] POST /api/auth/login  200  625.81 ms
POST /api/resevas 403 82.406 ms - 86
[BIB-0035] POST /api/resevas  403  150.29 ms
GET /api/auth/csrf 200 56.321 ms - 80
[BIB-0036] GET /api/auth/csrf  200  114.79 ms
POST /api/reservas 201 232.193 ms - 225
[BIB-0037] POST /api/reservas  201  287.29 ms

- Consulta pública (GET): El listado, búsqueda por texto, filtros, ordenamiento, paginación y detalle de una reserva continúan siendo públicos sin exponer datos sensibles de las cuentas.
 
 muestra obtenida de consola al salir de la cuenta propietaria
 
 Aplicación disponible en http://localhost:3000
GET / 200 83.583 ms - 1274
[BIB-0001] GET /  200  161.86 ms
GET /css/estilos.css 304 2.393 ms - -
[BIB-0002] GET /css/estilos.css  304  3.41 ms
POST /auth/salir 303 150.556 ms - 109
[BIB-0003] POST /auth/salir  303  151.51 ms
GET /css/estilos.css 304 0.402 ms - -
[BIB-0005] GET /css/estilos.css  304  1.12 ms
GET /auth/login 200 12.306 ms - 1531
[BIB-0004] GET /auth/login  200  109.80 ms


resultado obtenido por consola 
[BIB-0039] GET /api/reservas?=pagina  400  111.05 ms
GET /api/reservas?pagina=2 200 168.515 ms - 459
[BIB-0040] GET /api/reservas?pagina=2  200  226.79 ms



- Modificación y eliminación (PUT, PATCH, DELETE y formularios web equivalentes): Antes de operar, el servicio verifica que el ID sea válido, que exista sesión (401 en API / redirección a /auth/login en web), que el registro exista (404) y que documento.propietario coincida con el usuario autenticado (403). Las consultas de escritura en MongoDB filtran simultáneamente por { _id: id, propietario: usuarioId }. En reemplazos completos (PUT), el servicio conserva el propietario original; en actualizaciones parciales (PATCH), propietario queda excluido de los campos editables.

practica por consola 
[BIB-0046] POST /api/auth/csrf  403  124.99 ms
GET /api/auth/csrf 200 57.741 ms - 80
[BIB-0047] GET /api/auth/csrf  200  116.96 ms
POST /api/reservas/6b1a12c3b4350ffa350dd880 404 57.566 ms - 31
[BIB-0048] POST /api/reservas/6b1a12c3b4350ffa350dd880  404  116.50 ms
DELETE /api/reservas/6b1a12c3b4350ffa350dd880 204 172.566 ms - -
[BIB-0049] DELETE /api/reservas/6b1a12c3b4350ffa350dd880  204  287.03 ms



- Interfaz web: La vista de detalle muestra los enlaces de editar, cambiar/estado, eliminar y ver cuenta creadora únicamente cuando usuario && usuario.id === reserva.propietario. Si un usuario accede por URL directa o envía un POST sobre una reserva ajena, el servidor rechaza la operación con 403.

ejercicio de consola practica

[BIB-0013] GET /css/estilos.css  304  0.82 ms
GET /reservas?q=&sala=&orden=estudiante&limite=2&pagina=2 200 177.710 ms - 3264
[BIB-0012] GET /reservas?q=&sala=&orden=estudiante&limite=2&pagina=2  200  234.82 ms
GET /css/estilos.css 304 0.337 ms - -
[BIB-0015] GET /css/estilos.css  304  0.61 ms
GET /reservas/6b1843fe6308cc50ff90ac11 200 117.986 ms - 1637
[BIB-0014] GET /reservas/6b1843fe6308cc50ff90ac11  200  178.14 ms
GET /css/estilos.css 304 0.570 ms - -
[BIB-0017] GET /css/estilos.css  304  1.03 ms
GET /reservas/6b1843fe6308cc50ff90ac11/estado 200 208.533 ms - 1809
[BIB-0016] GET /reservas/6b1843fe6308cc50ff90ac11/estado  200  267.66 ms
POST /reservas/6b1843fe6308cc50ff90ac11/estado 303 335.490 ms - 132
[BIB-0018] POST /reservas/6b1843fe6308cc50ff90ac11/estado  303  404.47 ms
GET /css/estilos.css 304 0.459 ms - -
[BIB-0020] GET /css/estilos.css  304  0.80 ms
GET /reservas/6b1843fe6308cc50ff90ac11 200 157.171 ms - 1638
[BIB-0019] GET /reservas/6b1843fe6308cc50ff90ac11  200  214.39 ms


## Relación entre documentos y uso de populate


Cada reserva almacena únicamente el identificador (ObjectId) de la cuenta que la creó en el campo propietario, evitando duplicar el email o copiar credenciales dentro del documento de la reserva.


Para la lectura privada de la cuenta creadora (GET /reservas/:id/autor y GET /api/reservas/:id/autor):


- El servicio comprueba primero la propiedad del registro (401 sin sesión, 403 si pertenece a otra cuenta, 404 si no existe).


- Luego ejecuta .populate("propietario", "email"), lo que instruye a Mongoose a resolver la referencia hacia la colección usuarios trayendo únicamente el email y el _id, excluyendo por completo claveHash.


- Si la cuenta relacionada ya no existe en la base de datos, el servicio devuelve null y la aplicación informa la ausencia de forma controlada sin errores de plantilla.



## Protección de formularios (Cookies + Token CSRF)


El proyecto combina cookies de sesión (HttpOnly, SameSite, persistidas en MongoDB mediante connect-mongo) con un token CSRF por sesión generado con crypto.randomBytes(32).toString("hex") y validado con crypto.timingSafeEqual:


- Navegador (Web): El middleware guarda el token en req.session.csrfToken y lo expone en res.locals.csrfToken. Cada formulario POST (registro, login, salida, alta, edición, cambio parcial y eliminación) lo incluye en un campo oculto <input type="hidden" name="_csrf" value="<%= csrfToken %>">. Tras validarlo, el middleware elimina req.body._csrf antes de pasar a los validadores del recurso.


- API / Postman: El cliente solicita el token mediante GET /api/auth/csrf y lo envía en la cabecera X-CSRF-Token en cada petición de escritura (POST, PUT, PATCH, DELETE).


- Regeneración tras login o logout: Al iniciar o cerrar sesión se regenera la sesión en el servidor, invalidando el token anterior. Por ello, tras hacer login o logout es obligatorio recargar el formulario en el navegador o volver a consultar GET /api/auth/csrf en Postman antes de enviar la siguiente escritura.

resultado por de consola practica

## Limitación de intentos de ingreso y cabeceras de seguridad
POST /api/auth/login 401 645.142 ms - 44
[BIB-0026] POST /api/auth/login  401  706.33 ms
POST /api/auth/login 401 477.822 ms - 44
[BIB-0027] POST /api/auth/login  401  540.02 ms
POST /api/auth/login 401 463.676 ms - 44
[BIB-0028] POST /api/auth/login  401  522.16 ms
POST /api/auth/login 401 473.403 ms - 44
[BIB-0029] POST /api/auth/login  401  544.32 ms
POST /api/auth/login 401 462.456 ms - 44
[BIB-0030] POST /api/auth/login  401  519.65 ms
POST /api/auth/login 429 53.873 ms - 88
[BIB-0031] POST /api/auth/login  429  109.17 ms



- Rate limiting (express-rate-limit): Se aplica una única instancia compartida (windowMs: 15 * 60 * 1000, limit: 5, skipSuccessfulRequests: true) sobre POST /auth/login y POST /api/auth/login. Al sexto intento fallido consecutivo dentro de la ventana de 15 minutos, el servidor responde con estado 429 (JSON en API y página de aviso en web). Nota técnica: este contador vive en memoria del proceso Node.js (se reinicia si se detiene el servidor) y agrupa por dirección IP (varios usuarios detrás de una misma red o NAT comparten el límite), a diferencia de las sesiones, que se almacenan de forma persistente en MongoDB.


- Cabeceras HTTP (helmet): Configurado antes de los archivos estáticos y rutas para enviar X-Content-Type-Options: nosniff y Content-Security-Policy compatible con los estilos y scripts locales. En entorno local (NODE_ENV=development) se desactivan HSTS y upgrade-insecure-requests para operar sobre HTTP en localhost (la configuración HTTPS y proxy corresponde a despliegue en producción).


- Auditoría de dependencias (npm audit): Se revisaron las dependencias instaladas verificando el árbol generado en package-lock.json sin aplicar actualizaciones forzadas (--force) que alteren versiones compatibles del proyecto.




## Matriz de pruebas y resultados

| Caso de prueba | Interfaz / Método | Cuenta / Estado de sesión | Estado HTTP esperado | Estado obtenido y verificación |
| :--- | :--- | :--- | :---: | :--- |
| **Consulta pública del Sistema de Reservas** | `GET /reservas` y `GET /api/reservas` | Visitante sin sesión | `200` | Listado, búsqueda, filtros, orden y paginación operativos sin exponer emails ni hashes. |
| **Alta de reserva** | `POST /reservas` y `POST /api/reservas` | Cuenta A autenticada + token CSRF | `302` / `201` | Reserva creada con `propietario` asignado automáticamente al ID de la Cuenta A desde la sesión. |
| **Edición completa propia** | `PUT /api/reservas/:id` y `POST /reservas/:id/editar` | Cuenta Ana (Dueña) + token CSRF | `200` / `303` | Datos actualizados; el campo `propietario` se mantiene inalterado. |
| **Cambio parcial propio** | `PATCH /api/reservas/:id` y `POST` parcial web | Cuenta Ana (dueña) + token CSRF | `200` / `303` | Campo editable actualizado correctamente; `propietario` protegido frente a cambios. |
| **Eliminación propia** | `DELETE /api/reservas/:id` y `POST /reservas/:id/eliminar` | Cuenta Ana (dueña) + token CSRF | `204` / `303` | Reserva descartable eliminada; consulta posterior devuelve `404`. |
| **Escritura sobre reserva ajena** | `PUT`, `PATCH`, `DELETE` / `POST` web | Cuenta Bruno autenticada + token CSRF válido | `403` | Operación rechazada; `GET` posterior confirma que la reserva de Cuenta Ana no sufrió cambios. |
| **Acceso directo a formulario ajeno** | `GET /reservas/:id/editar` (o eliminar) | Cuenta Bruno autenticada | `403` | Renderiza vista de error `403` aunque los botones estén ocultos en el detalle. |
| **Escritura sin sesión (anónima)** | `POST /api/reservas` | Sin sesión + token CSRF anónimo | `401` | Rechazado por falta de autenticación; en web redirige a `/auth/login`. |
| **Token CSRF ausente o vencido** | `POST` / `PUT` / `PATCH` / `DELETE` | Con o sin sesión, sin token o previo al login | `403` | Bloqueado por el middleware CSRF antes de ejecutar validadores o modificar datos. |
| **Consulta privada del autor** | `GET /reservas/:id/autor` y `GET /api/reservas/:id/autor` | Cuenta Ana (dueña) vs. Cuenta Bruno (ajena) | `200` / `403` | Cuenta Ana recibe `{ id, email }` sin `claveHash`; Cuenta Bruno recibe `403`. |
| **Reserva antigua sin propietario** | `GET` y `PUT`/`PATCH`/`DELETE` | Cuenta Ana o Cuenta Bruno | `200` / `403` | Consultable en catálogo, pero bloqueada para edición/eliminación por cualquier cuenta. |
| **Bloqueo por intentos de login** | 5 fallos + 6.º `POST` en `/auth/login` o `/api/auth/login` | Credenciales inválidas + token CSRF válido | `401` (x5) → `429` | Contador compartido entre web y API bloquea el 6.º intento dentro de los 15 minutos. |
| **Cabeceras de seguridad** | `GET /` y `GET /api/reservas` | Cualquier cliente | `200` | Presencia de `Content-Security-Policy` y `X-Content-Type-Options: nosniff` sin romper estilos ni scripts. |





