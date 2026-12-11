# Proyecto-Lenguaje-de-Marcas

El trabajo es una API sobre algunas cartas de **Clash Royale** . Lo he hecho con html y css.

## Sobre los datos de la API

- **Fuente:** `https://royaleapi.com/`
- **Mantenimiento y documentación:** Documentación de la API y datos de referencia del juego.
- **Atribución:** Los nombres, los iconos y los datos pertenecen a los creadores.
- **Ejemplo de datos:** Se muestra un fragmento JSON de `Caballero` (`id`, `name`, `type`, `rarity`, `elixirCost`, `hitpoints`, `dps`, `releaseDate`, `image`, `summary`) y su paso a `<article>` en HTML.

## Páginas de la API

- `index.html`: Presenta el sitio y el origen de los datos, muestra tres cartas destacadas (*Caballero*, *Arqueras* y *Bola de Fuego*) con enlace a sus fichas e incluye un comandoque nosm deja escuchar un audio con la música del juego.
- `catalogo.html`: Agrupa las doce cartas en dos secciones (`Tropas` y `Hechizos`), mostrando su imagen, con su coste y su rareza, y el enlace a sus fichas.,
- Fichas (`arqueras.html`, `bola-de-fuego.html`, `caballero.html`): Muestran la descripción, `<figure>` con `<figcaption>` y `<dl>` con su tipo, su rareza, su coste de elixir, sus puntos de salud base (`PS`), su daño por segundo base (`DPS`) y la fecha de su lanzamiento (`<time datetime="2016-01-04">`).
- `comparativa.html`: Aquí hay una tabla comparativa con ocho cartas de la API. Además, se hacen medias y resúmenes entre estas.
- `sobre-los-datos.html`: Explica el origen, el mantenimiento y la atribución, y compara un fragmento JSON con su conversión a html.
- `propuesta.html`: Formulario con tres `<fieldset>` (`Identificación y clasificación`, `Estadísticas y fecha`, `Imagen y descripción`), los campos obligatorios están marcados con `*` y la validación html (`required`, `minlength`, `maxlength`, `min`, `max`, `step`, `type="url"` y `type="date"`).

## El css de la API

- Está hecho en el archivo `styles.css`.

- Tiene cosas puestas como el `box-sizing: border-box`, `Arial, sans-serif`, `max-width: 1000px` en `main` y `border-radius: 8px` en `article`.

- Tiene el comando `@media (prefers-color-scheme: dark)` con las variables `:root` (`--color-primary`, `--bg-primary`, `--color-secondary` y `--bg-secondary`).
