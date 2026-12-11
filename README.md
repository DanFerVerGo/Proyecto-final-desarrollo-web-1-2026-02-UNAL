# Pelis XD

Catálogo de películas hecho con JavaScript Vanilla para el proyecto final de Desarrollo Web 1 (2026-02). Las películas se piden a una API REST pública y se muestran en tarjetas con paginación.

Integrantes:

- Daniel Fernando Verdecia Goyeneche: 1006456802
- Juan Diego Cardenas Acevedo: 1018231065

## API utilizada

[DevsApiHub, API de películas](https://devsapihub.com/docs/api-movies)

Se usa un solo endpoint con una petición GET:

```
GET https://devsapihub.com/api-movies
```

Devuelve un arreglo de películas (al hacer el proyecto eran 30). De cada una se usan `title`, `year`, `image_url` y `stars` (calificación de 0 a 5).

Esta API no trae paginación propia, así que la lista se pide una sola vez y se divide en páginas de 12 tarjetas en el navegador. El tamaño de página se cambia en la constante `POR_PAGINA` de `js/views/home.js`.

## Estructura del proyecto

```
movies-app/
├── index.html
├── package.json
├── README.md
├── css/
│   └── styles.css
├── img/
│   └── favicon.svg
└── js/
    ├── main.js
    ├── components/
    │   ├── card.js
    │   ├── pagination.js
    │   └── snow.js
    ├── services/
    │   └── api.js
    └── views/
        └── home.js
```

- `index.html`: estructura de la página. Las tarjetas no están escritas aquí, se crean con JavaScript.
- `css/styles.css`: estilos de la página, las tarjetas, la paginación y la nieve.
- `js/main.js`: punto de entrada. Pide las películas al servicio y se las pasa a la vista.
- `js/services/api.js`: `obtenerPeliculas()`, que hace el `fetch` con `async` y `await`.
- `js/components/card.js`: `crearTarjeta()`, devuelve la tarjeta de una película con póster, título, año y calificación.
- `js/components/pagination.js`: `crearPaginacion()`, devuelve la barra con los botones de página.
- `js/components/snow.js`: `iniciarNieve()`, efecto de nieve decorativo. Crea los copos con JavaScript y los anima con CSS.
- `js/views/home.js`: vista principal. Divide la lista en páginas, dibuja las tarjetas y muestra los mensajes de carga y de error.

## Cómo ejecutarlo

El proyecto usa módulos de JavaScript (`import` y `export`), por eso no funciona abriendo `index.html` con doble clic. Hay que servirlo desde un servidor local. Algunas opciones:

Con npm (hay que tener Node.js instalado):

```
npm start
```

Se abre solo en http://localhost:5500.

Con la extensión Live Server de VS Code: clic derecho sobre `index.html` y "Open with Live Server".

Con Python:

```
python -m http.server 5500
```

y luego entrar a http://localhost:5500.

Se necesita conexión a internet porque tanto los datos como los pósters vienen de la API.
