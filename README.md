# Proyecto3A

Proyecto académico de detección y registro de mediciones ambientales. La solución integra una placa Arduino con comunicación BLE, una aplicación Android, una API REST y una interfaz web para consultar los datos almacenados.

## Contenido del repositorio

- `src/ARDUINO/HolaMundoIBeacon/`: firmware para la placa Arduino, el sensor de medición y la emisión BLE mediante iBeacon.
- `src/ANDROID/DetBLE/`: aplicación Android que recibe la información BLE y permite enviar mediciones a la API.
- `src/API/`: servidor Node.js con Express y conexión a MySQL.
- `src/UI/`: interfaz web que consulta y muestra las mediciones mediante DataTables.
- `src/medicionesaire.sql`: esquema y datos iniciales de la base de datos.
- `doc/`: documentación, diseños y pruebas del proyecto.

## Requisitos

- Node.js y npm.
- XAMPP o un servidor compatible con Apache y MySQL/MariaDB.
- Android Studio para ejecutar la aplicación Android.
- Arduino IDE y las bibliotecas necesarias por el proyecto para cargar el firmware en la placa compatible.

Para comprobar Node.js y npm:

```bash
node -v
npm -v
```

## Instalación y configuración

### 1. Base de datos

1. Inicia Apache y MySQL desde el panel de XAMPP.
2. Abre phpMyAdmin.
3. Importa el archivo `src/medicionesaire.sql`.
4. Confirma que se haya creado la base de datos `medicionesaire`.

La conexión predeterminada de la API utiliza `localhost`, el usuario `root`, una contraseña vacía y el puerto `3306`. Si tu configuración de MySQL es distinta, modifica los valores en `src/API/db.js`.

### 2. API REST

Desde la raíz del repositorio:

```bash
cd src/API
npm install
node index.js
```

La API estará disponible en `http://localhost:3000`.

Las rutas principales son:

| Método | Ruta | Función |
| --- | --- | --- |
| `GET` | `/users` | Lista los usuarios. |
| `POST` | `/users` | Crea un usuario. |
| `PUT` | `/users/:id` | Actualiza un usuario. |
| `GET` | `/mediciones` | Lista las mediciones registradas. |
| `POST` | `/mediciones` | Registra una medición. |
| `GET` | `/tipomedicion` | Lista los tipos de medición. |
| `POST` | `/tipomedicion` | Crea un tipo de medición. |
| `PUT` | `/tipomedicion/:id` | Actualiza un tipo de medición. |

Ejemplos adicionales de peticiones están disponibles en `src/API/testapi.http`.

### 3. Interfaz web

Coloca la carpeta `src/UI` dentro del directorio publicado por Apache o sirve estos archivos con un servidor web. Luego abre `mediciones.html` en el navegador.

La página espera que la API esté ejecutándose en `http://localhost:3000`. Si se abre desde otro equipo, actualiza el valor de `API_URL` en `src/UI/mediciones.html` con la dirección accesible del servidor.

### 4. Aplicación Android

Abre `src/ANDROID/DetBLE` como proyecto en Android Studio y ejecuta la aplicación en un dispositivo o emulador compatible con BLE.

Introduce la dirección IP desde la que sea accesible la API. Para un emulador Android que se ejecuta en el mismo equipo, usa habitualmente `10.0.2.2`; en un dispositivo físico, usa la dirección IP local del equipo servidor.

### 5. Dispositivo Arduino

Abre `src/ARDUINO/HolaMundoIBeacon/HolaMundoIBeacon.ino` en Arduino IDE, configura el tipo de placa y el puerto serie, instala las dependencias indicadas por el propio proyecto y carga el firmware.

## Pruebas

Las pruebas unitarias de la API utilizan Jest y no requieren modificar la base de datos real:

```bash
cd src/API
npm test
```
