# Frontend Dragon Ball

Aplicación hecha con **Vue 3 + Quasar** que consume la
[Dragon Ball API](https://web.dragonball-api.com/) y muestra los personajes
en tarjetas, con un **buscador** por nombre en la parte superior.

## Componentes
- `SearchBar.vue` — barra de búsqueda (filtra por nombre).
- `CharacterCard.vue` — tarjeta de un personaje (imagen, nombre, raza, ki...).
- `CharacterList.vue` — obtiene los datos de la API, los filtra y los muestra en grilla.

## Cómo correrlo
```bash
npm install
quasar dev
```
Abre http://localhost:9000

## Compilar para producción
```bash
quasar build
```
Los archivos quedan en `dist/spa`.
