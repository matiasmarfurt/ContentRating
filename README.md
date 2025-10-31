# 🧪 Lab: Componente ContentRating

Repositorio del laboratorio del curso **Desarrollo de aplicaciones Front-End con React** (IBM - Coursera).

## 🧩 Descripción

El objetivo es crear un componente `ContentRating.jsx` que permita al usuario indicar si algo le gusta o no, actualizando el estado del componente con cada interacción.

## 📋 Detalles del componente

En el constructor se declaran tres variables de estado:

- 👍 `likes`
- 👎 `dislikes`
- 🧮 `totalRatings`

Dentro del método `render()` se muestra:

- Un párrafo con el texto:  
  **"El total de valoraciones es:"** seguido del valor dinámico de `totalRatings`.
- Dos botones:
  - **Me gusta:** incrementa `likes` y `totalRatings`.
  - **No me gusta:** incrementa `dislikes` y `totalRatings`.

## ⚙️ Tecnologías

- React
- JavaScript (ES6)
- JSX
