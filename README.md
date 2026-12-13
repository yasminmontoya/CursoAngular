# Curso de Angular: Wishlist de destinos de viaje

Proyecto que hice durante un curso de Angular. Es una aplicación web para armar una lista de deseos de destinos de viaje, con un pequeño servidor en Express que hace de API.

## Funcionalidades

- Agregar, listar y ver el detalle de destinos de viaje.
- Búsqueda de ciudades con autocompletado, que consulta la API.
- Inicio de sesión y rutas protegidas con *guards*.
- Sección de vuelos con rutas anidadas.
- Manejo de estado con NgRx (store y effects).
- Guardado local con IndexedDB (Dexie).
- Traducciones con ngx-translate.
- Mapa con Mapbox (ngx-mapbox-gl).
- Pruebas unitarias con Karma y pruebas de punta a punta con Cypress.
- Integración continua con CircleCI.

## Tecnologías

Angular 16 · TypeScript · NgRx · Bootstrap 5 · Dexie · Mapbox · Cypress · Node.js / Express

## Estructura

```
angular-wishlist/   Aplicación Angular
express-server/     API de apoyo (ciudades, mis destinos, traducciones)
.circleci/          Configuración de integración continua
```

## Cómo ejecutarlo

1. Inicia la API:
   ```bash
   cd express-server
   npm install
   node app.js
   ```
2. En otra terminal, inicia la aplicación:
   ```bash
   cd angular-wishlist
   npm install
   npm start
   ```
3. Abre `http://localhost:4200/`.

Para el mapa necesitas tu propio token de Mapbox.

## Pruebas

```bash
cd angular-wishlist
npm test             # pruebas unitarias
npx cypress open     # pruebas e2e
```

## Autora

Yasmin Montoya · [GitHub](https://github.com/yasminmontoya)
