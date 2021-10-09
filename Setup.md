Setup del Proyecto

El proyecto Recetaris está organizado en 2 proyectos separados, uno para el backend y el otro para el frontend

## Backend

Server de backedn construido con [NodeJS](https://nodejs.org/) y [Express](https://expressjs.com/).

### Configuración

Crear un archivo `.env` (se puede usar como referencia el archivo `.env.example`)

```bash
cp .env.example .env
```

Completar la configuración necesaria:

```dotenv
NODE_ENV=development
HOST=127.0.0.1
PORT=3000
MONGO_URL=<completar con URL de MongoDB>
```

### Setup

```bash
# instalar dependencias
$ npm install

# iniciar servidor (con hot-reload) en localhost:3000
$ npm run start
```

### Tests

```bash
# ejecutar tests
$ npm run test
```

## Frontend

Frontend construido con [NuxtJS](https://nuxtjs.org).

## Setup

```bash
# instalar dependencias
$ npm install

# iniciar servidor (con hot-reload) en localhost:3000
$ npm run dev

# build estático del proyecto
$ npm run generate
```