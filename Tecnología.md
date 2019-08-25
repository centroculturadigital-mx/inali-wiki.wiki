# Repositorios

- [inali-backend](https://github.com/centroculturadigital-mx/inali-backend/)
- [inali-frontend](https://github.com/centroculturadigital-mx/inali-frontend)
- [inali-cms](https://github.com/centroculturadigital-mx/inali-cms)
- [inali-tests](https://github.com/ccd-adc-dev/test.touch/) ver en línea [en este enlace](http://138.68.209.123:8080/)

# Contenedores

- docker
  - db
     - mongo
  - backend
     - node
  - seed
     - mongoose-data-seed
  - cms
     - node
  - front
     - node

# App servidor

- koa.js
- mongoose
- graphql
  - graphiql


# CMS

- React
- Apollo

# Front-End: Versión Web

- React
- SSR
- Apollo

# Front-End: Versión mapa multiusuario

- se tiene que definir la "escala" de las medidas de los elementos y componentes , para que se pueda desplegar de manera sencilla a lo largo de distintos tamaños de pantalla y resoluciones.



# Seed
- node
- mongoose
- mongoose-data-seed

## Integración continua

- Repositorio de código central
- Automatizar el __build__ 
- Correr tests unitarias durante el __build__ 
- Commits diarios
- Cada commit debe de hacer correctamente el  __build__
- El __build__ corre rápidamente 
- Pruebas en servidor de __montaje__ con datos de __producción__
- La app se actualiza fácilmente cuando se sube una nueva versión
- Las actualizaciones son visibles para todas
- Automatización del despliegue (__deploy__)