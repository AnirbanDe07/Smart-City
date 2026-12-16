# Smart City Management

Plataforma web de demostracion para servicios de educacion, transporte y seguridad vial. Incluye una interfaz HTML/CSS/JavaScript, un servidor Express y endpoints que leen y escriben datos en MongoDB.

> El proyecto es un prototipo academico. Las funciones dependen de que MongoDB tenga datos cargados; los pagos son simulados y no hay seguimiento de vehiculos en tiempo real.

## Funcionalidades

### Educacion
- Consulta de instituciones y reseñas de exalumnos.
- Becas, preguntas de examen y material de aprendizaje.
- Comparacion de costos universitarios y oportunidades extracurriculares.

### Transporte
- Consulta y busqueda de rutas de transporte publico.
- Busqueda de viajes multimodales, viajes privados y comparacion de tarifas.
- Consulta de estacionamientos, estaciones de carga para vehiculos electricos y estaciones de combustible.
- Busqueda de conductores y reseñas, consulta de tickets, reserva simulada y comentarios de pasajeros.
- Reportes de objetos perdidos.

### Seguridad vial y servicios ciudadanos
- Consulta y registro de accidentes y condiciones de carretera.
- Contactos de emergencia.
- Informacion de seguridad vial, accidentes relacionados con conducir bajo los efectos del alcohol y horas de mayor actividad peatonal.

La aplicacion no incluye integraciones activas con operadores de transporte, servicios de mapas en tiempo real ni pasarelas de pago reales. Los resultados dinamicos se obtienen de MongoDB.

## Tecnologias

| Area | Tecnologia |
| --- | --- |
| Servidor | Node.js, Express 4 |
| Base de datos | MongoDB con Mongoose 8 |
| Interfaz | HTML, CSS y JavaScript |
| Mapas | Leaflet |
| Correo | Nodemailer (configuracion Gmail en algunas operaciones) |
| Pruebas | Jest |

## Requisitos

- Node.js y npm.
- MongoDB local o una instancia MongoDB accesible por la red.
- Git para clonar el repositorio.
- Credenciales de correo validas solo si se desea probar el envio de correos; consulta [Seguridad y limitaciones](#seguridad-y-limitaciones).

## Instalacion y ejecucion

Clona el repositorio e instala las dependencias:

```bash
git clone https://github.com/AnirbanDe07/Smart-City.git
cd Smart-City
npm install
```

Crea el archivo local de variables de entorno a partir de la plantilla.

En Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

En macOS o Linux:

```bash
cp .env.example .env
```

Configura `.env` con una URI de MongoDB. La plantilla usa esta direccion local e incluye variables opcionales para sesiones y correo:

```dotenv
MONGO_URI=mongodb://localhost:27017/smart_city
SESSION_SECRET=replace-with-a-long-random-secret
EMAIL_USER=
EMAIL_PASS=
EMAIL_FROM=
ALERT_RECIPIENTS=
```

`ALERT_RECIPIENTS` acepta direcciones separadas por comas. Para correo Gmail, configura una cuenta y una contrasena de aplicacion en `EMAIL_USER` y `EMAIL_PASS`; `EMAIL_FROM` puede personalizar el remitente. No compartas ni confirmes el archivo `.env`.

Inicia MongoDB antes de arrancar la aplicacion. Despues ejecuta:

```bash
npm start
```

Abre [http://localhost:3000/home](http://localhost:3000/home). El servidor escucha en el puerto `3000`, definido directamente en `index.js`.

Para desarrollo con reinicio automatico:

```bash
npm run dev
```

El servidor puede servir las paginas aunque MongoDB no este disponible, pero las operaciones que consultan o modifican la base de datos fallaran. La aplicacion no incluye un script para cargar datos iniciales.

## Scripts de npm

| Comando | Descripcion |
| --- | --- |
| `npm start` | Inicia el servidor con Node.js. |
| `npm run dev` | Inicia el servidor con Nodemon. |
| `npm test` | Ejecuta Jest. La suite actual necesita correcciones; ver [Estado conocido](#estado-conocido). |
| `npm run lint` | Ejecuta ESLint con `--fix`, por lo que puede modificar archivos. |
| `npm run build` | Vuelve a ejecutar `npm install`; no compila el frontend. |

## Estructura del proyecto

```text
.
|-- index.js             # Servidor Express, modelos y API
|-- package.json         # Dependencias y scripts npm
|-- package-lock.json    # Versiones fijadas de dependencias
|-- .env.example         # Plantilla de configuracion local
|-- public/              # Paginas, estilos, scripts e imagenes del frontend
`-- __tests__/           # Pruebas Jest
```

Express publica `public/` como contenido estatico y define las rutas de pagina y API en `index.js`.

## Paginas disponibles

| Area | Rutas |
| --- | --- |
| Navegacion y cuenta | `/home`, `/login`, `/logout`, `/about`, `/bookmarks` |
| Educacion | `/education`, `/institutions`, `/main_institutions`, `/all_institutions`, `/alumni_reviews`, `/online_learning`, `/public_exams`, `/exams1`, `/quespapers`, `/scholarships`, `/comparecosts_univ`, `/extracurcillar_opportunities` |
| Transporte | `/transportation`, `/public_transport`, `/public_schedule`, `/private_transport`, `/private_ride_prices`, `/booking_privateride`, `/pre_booking`, `/feedback_publictransport`, `/thank_you`, `/multimodal_journey`, `/carpooling`, `/farecomparision`, `/nearbyparking`, `/nearbyevstations`, `/nearbyfuels`, `/lost_items` |
| Seguridad y comunidad | `/road_safety`, `/roadsafety`, `/contacts`, `/accidents`, `/road_conditions`, `/drunk_driving`, `/pedestrian_hours` |

Los nombres de las rutas se conservan tal como estan definidos en el servidor, incluidos algunos nombres historicos con errores ortograficos.

## API HTTP

Las rutas que reciben datos esperan JSON. Las operaciones de escritura usan los metodos indicados.

| Metodo y ruta | Funcion |
| --- | --- |
| `POST /api/login` | Valida credenciales de usuario. |
| `POST /api/register` | Registra una cuenta. |
| `GET /api/institutions` | Lista instituciones y sus datos de clasificacion. |
| `GET /api/allInstitutionReviews` | Combina instituciones y reseñas. |
| `GET /api/all_institutions` | Lista instituciones del catalogo general. |
| `GET /api/scholarships` | Lista becas. |
| `GET /api/questions` | Lista universidades incluidas en el banco de preguntas. |
| `GET /api/questions/:university` | Lista preguntas de una universidad. |
| `GET /api/universities` | Lista datos de costo universitario. |
| `POST /api/universities` | Agrega un registro de costo universitario. |
| `GET /api/contacts` | Lista contactos de emergencia. |
| `GET /api/accidents` | Lista accidentes. |
| `GET /api/accidents/:id` | Consulta un accidente por identificador. |
| `POST /api/accidents` | Registra un accidente y trata de enviar una alerta por correo. |
| `PUT /api/accidents/:id` | Actualiza un accidente. |
| `GET /api/drunk_driving` | Consulta datos de accidentes relacionados con alcohol. |
| `GET /api/pedestrian_hours` | Consulta horas de mayor actividad peatonal. |
| `GET /api/road_conditions` | Lista condiciones reportadas de carreteras. |
| `POST /api/road_conditions` | Registra una condicion de carretera. |
| `GET /api/public_transport` | Lista rutas de transporte publico. |
| `GET /api/search_transport` | Busca transporte por origen, destino y parada intermedia opcional. |
| `GET /api/randomDriver` | Devuelve un conductor disponible al azar. |
| `GET /api/driverReviews?id=...` | Consulta reseñas de un conductor. |
| `GET /api/validateTicket?ticketid=...&vehicleType=...` | Comprueba si existe un ticket. |
| `PUT /api/updateFeedback/:ticketid` | Actualiza calificacion y comentario de un ticket. |
| `GET /api/searchTickets?source=...&destination=...` | Busca reservas por origen y destino. |
| `POST /api/processPayment` | Simula el pago de una reserva y envia confirmacion por correo. |
| `POST /api/lost_items` | Registra un objeto perdido y trata de enviar confirmacion por correo. |
| `GET /api/lost_items?lost_id=...` | Lista reportes de objetos perdidos; acepta filtro por identificador. |
| `GET /api/search_multimodal?origin=...&destination=...` | Busca rutas multimodales por origen y destino. |
| `GET /api/nearbyparking` | Lista estacionamientos. |
| `GET /api/evstations?city=...` | Lista estaciones de carga; el filtro por ciudad es opcional. |
| `GET /api/nearbyfuels` | Lista estaciones de combustible. |
| `GET /api/fare_comparison?start=...&end=...` | Busca comparaciones de tarifas para un trayecto. |
| `GET /api/rides` | Lista opciones de viaje privado. |

## Datos de MongoDB

Mongoose lee o escribe en las colecciones `login_details`, `emergency_contacts`, `accidents`, `tickets`, `bookings`, `institutions`, `institution_reviews`, `drivers_privaterides`, `driver_reviews`, `drunk_and_drives`, `pedestrian_hours`, `road_conditions`, `public_transports`, `lost_items`, `multimodal_routes`, `nearbyparkings`, `nearbyevs`, `nearbyfuelstations`, `all_institutions`, `scholarships`, `questionbanks`, `univcosts`, `fare_comparisons` y `urbanmobilites`.

La base debe contener documentos compatibles con los modelos declarados en `index.js` para que las paginas dinamicas muestren informacion. No se incluye migracion ni carga inicial de datos.

## Seguridad y limitaciones

- No uses este prototipo en produccion sin una revision de seguridad. El secreto de sesion se configura mediante `SESSION_SECRET`; si se omite, se genera uno nuevo al iniciar el servidor y las sesiones se invalidan al reiniciarlo.
- Las credenciales de correo y los destinatarios se configuran mediante variables de entorno. Los valores que estuvieron en el historial publico del repositorio de origen deben revocarse o rotarse; eliminarlos del codigo actual no invalida credenciales ya expuestas.
- El archivo `.env` esta excluido de Git. No subas credenciales, tokens ni datos personales al repositorio.
- Las contraseñas de las cuentas se comparan como texto sin hash. Se debe implementar almacenamiento con hash y una estrategia segura de autenticacion antes de un despliegue real.
- `express-session` usa la configuracion predeterminada de almacenamiento en memoria; las sesiones no estan preparadas para despliegue distribuido.
- El procesamiento de pagos es una simulacion: no hay pasarela ni transaccion financiera real.
- El envio de correo depende de credenciales Gmail y puede fallar si no estan configuradas correctamente.
- Sin MongoDB disponible, la interfaz estatica puede cargar, pero los endpoints de datos no tienen acceso a sus colecciones.
- La ruta `GET /api/fare_comparison` debe verificarse: el controlador hace referencia a `FareModel`, mientras que el modelo declarado se llama `FareComparison`.

## Estado conocido

- `npm test` actualmente no completa: `__tests__/auth.test.js` requiere `../models/Login`, archivo que no existe en el repositorio. La prueba tambien espera una instancia MongoDB de pruebas en `mongodb://localhost:27017/smart_city_test`.
- El servidor atrapa y registra un fallo inicial de conexion a MongoDB para que las paginas estaticas puedan seguir sirviendose; esto no habilita las funciones de base de datos.
- El README describe las rutas encontradas en `index.js`; no implica que cada flujo haya sido validado de extremo a extremo.

## Contribuciones

1. Crea un fork del repositorio.
2. Crea una rama para el cambio: `git checkout -b feature/nombre-del-cambio`.
3. Implementa y prueba el cambio.
4. Envia la rama a tu fork y abre un Pull Request con una descripcion del cambio.

## Repositorio y demo

- Repositorio: [AnirbanDe07/Smart-City](https://github.com/AnirbanDe07/Smart-City)
- Repositorio de origen: [PrasadSimhadri/Smart-City-Management](https://github.com/PrasadSimhadri/Smart-City-Management)
- La version anterior del README enlazaba una demo en [smart-city-mngmnt.vercel.app/home](https://smart-city-mngmnt.vercel.app/home); su disponibilidad y estado actual no se han verificado.
