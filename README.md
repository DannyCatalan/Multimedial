<style>
body { background: #fff !important; }
body, p, li, td, th, h1, h2, h3, h4, h5, h6, summary {
  color: #000 !important;
  font-family: "Courier New", monospace !important;
}
h1, h2, h3, h4, h5, h6 { border-bottom: none !important; font-weight: normal; letter-spacing: 3px; }
h1, h2 { text-transform: uppercase; }
h4, h5 { color: #999 !important; }
summary { cursor: pointer; color: #999 !important; letter-spacing: 3px; padding: 8px 0; }
summary:hover { color: #000 !important; }
a { color: #000 !important; text-decoration: underline; text-underline-offset: 6px; }
a:hover { opacity: 0.6; }
code {
  background: #f2f2f2 !important;
  color: #000 !important;
  font-family: "Courier New", monospace !important;
  padding: 2px 6px;
  border-radius: 0;
}
pre code { background: none !important; padding: 0; }
pre { background: #f2f2f2 !important; color: #000 !important; border: 1px solid #000; border-radius: 0; }
hr { border: none; border-top: 1px solid #000; margin: 12px 0; }
h4 { margin: 12px 0 8px; }

.bloque { background: #fff; border: 1px solid #000; border-radius: 0; padding: 20px; margin: 8px 0 12px; transition: 0.3s; }
.bloque:hover { opacity: 0.85; }
.bloque img { width: 100%; border-radius: 0; }
.sin-linea { border-bottom: none !important; }

/* Ejercicio 5: demos */
.e5-comp { display: flex; gap: 10px; height: 200px; }
.e5-grande { flex: 3; background: #000; }
.e5-col { display: flex; flex-direction: column; gap: 10px; }
.e5-med { flex: 2; }
.e5-peq { flex: 1; }
.e5-col > div { flex: 1; }
.e5-nav { display: flex; background: #000; overflow: hidden; }
.e5-nav a { color: #fff !important; padding: 14px 20px; text-decoration: none; letter-spacing: 3px; }
.e5-nav a:hover { background: #999; }
.e5-side { display: flex; flex-direction: column; width: 200px; background: #000; overflow: hidden; }
.e5-side a { color: #fff !important; padding: 15px; text-decoration: none; letter-spacing: 3px; }
.e5-side a:hover { background: #999; }

/* Ejercicios 1 a 4: demos */
.e1-boton { display: inline-block; font-size: 11px; letter-spacing: 2px; color: #000 !important; text-decoration: none; border: 1px solid #000; padding: 10px 14px; text-align: center; }
.e1-boton:hover { background-color: #000; color: #fff !important; opacity: 1; }
.e2-cont { display: flex; justify-content: space-around; }
.e2-caja { background-color: #ccc; padding: 20px; }
.e3-pantalla { display: flex; justify-content: center; align-items: center; height: 200px; border: 1px solid #000; }
.e3-caja { background-color: #000; color: #fff; padding: 30px; }
.bloque .e4-img { width: 300px; max-width: 100%; height: 200px; object-fit: cover; border: 5px solid #000; margin: 0; }

/* Zoom de imágenes */
#zoom-fondo { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(255, 255, 255, 0.95); z-index: 9000; justify-content: center; align-items: center; padding: 20px; box-sizing: border-box; }
#zoom-fondo img { max-width: 95%; max-height: 95%; }

/* Tablas y etapas */
table { border-collapse: collapse; width: 100%; margin: 12px 0; }
th, td { border: 1px solid #000; padding: 8px 10px; text-align: left; background: #fff !important; }
th { background: #f2f2f2 !important; letter-spacing: 2px; text-transform: uppercase; font-weight: normal; }
.pill { display: inline-block; background: #fff; border: 1px solid #000; border-radius: 0; padding: 4px 14px; margin: 4px 0; }
</style>

# **Multimedial**

<img src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/unnamed.gif" width="auto" height="auto" />


### Exploración creativa de arte, tecnología y medios digitales interactivos. ๋࣭ ⭑⚝

### index
## UNIDAD I. [Hipervínculo](#hipervinculo) <br> 
1. [Mi primera página](#mi-primera-pagina) <br>
2. [Enlaces - Links](#enlaces) <br>
3. [Mini sitio / 3 páginas conectadas](#mini-sitio) <br>
4. [CSS intermedio: interacción y layout](#css-intermedio) <br>
5. [Mi sitio web experimental / portafolio](#mi-sitio-experimental) <br>

## UNIDAD II. [Programación visual creativa basada en nodos](#programacion-visual) <br>
1. [Introducción a TouchDesigner](#touchdesigner) <br>
2. [Ejercicio LSystem](#lsystem) <br>
3. [Ejercicio Point](#point) <br>
4. [Uso ComfyUI](#comfyai) <br>
5. [Ejercicio Final](#ejercicio-final) <br>

<p align="center" style="letter-spacing: 6px;">✮ ⋆ ˚｡𖦹 ⋆｡°✩</p>

<a id="hipervinculo"></a>

## UNIDAD I.  <br>

<h3 id="mi-primera-pagina">1. Mi primera página</h3>

<div class="bloque" markdown="1">

Mi primera página es la portada de mi sitio (`index.html`): un solo título, «Tráns-ito Marica», centrado en la pantalla, con un menú debajo. Usa la misma idea de centrar con flexbox: el `body` ocupa toda la altura de la pantalla y centra su contenido.

<details markdown="1">
<summary>Ver código: index.html</summary>

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Multimedial</title>

<style>

  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  body {
    background-color: white;
    color: black;
    font-family: "Courier New", monospace;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 60px;
  }

  .titulo {
    text-align: center;
  }

  /* "Marica" con subrayado negro y enlace al manifiesto */
  .marica {
    color: black;
    text-decoration: underline;
    text-decoration-color: black;
    text-underline-offset: 6px;
  }

  .marica:hover {
    opacity: 0.6;
  }

  /* Menú debajo del título */
  .menu-principal {
    display: flex;
    gap: 40px;
    justify-content: center;
    margin-top: 20px;
  }

  .menu-principal a {
    font-size: 20px;
    letter-spacing: 3px;
    color: #999;
    text-decoration: none;
  }

  .menu-principal a:hover {
    color: black;
  }

</style>

</head>

<body>

  <div class="titulo">

    Tráns-ito <a href="manifiesto.html" class="marica">Marica</a>

    <div class="menu-principal">
      <a href="obra.html">OBRA</a>
      <a href="contacto.html">CONTACTO</a>
    </div>

  </div>

</body>
</html>
```

</details>

</div>

<hr>

<h3 id="enlaces">2. Enlaces (links)</h3>

<div class="bloque" markdown="1">

### **Ejemplo 1: enlace básico**

Del menú de mi portada:

```html
<a href="obra.html">OBRA</a>
```

- `<a>`: etiqueta de enlace.
- `href`: atributo que indica a qué página se va a enlazar.
- `"obra.html"`: archivo o dirección a la que se va.
- `OBRA`: texto visible del enlace.
- `</a>`: cierre de la etiqueta.

Cuando una persona hace clic en «OBRA», el navegador abre `obra.html`.

<hr>

### **Ejemplo 2: navegación entre páginas**

En la portada, «Marica» lleva al manifiesto y el menú lleva a obra y a contacto:

```html
Tráns-ito <a href="manifiesto.html" class="marica">Marica</a>

<div class="menu-principal">
  <a href="obra.html">OBRA</a>
  <a href="contacto.html">CONTACTO</a>
</div>
```

En las demás páginas hay un menú lateral. El logo vuelve a la portada:

```html
<nav class="menu">
  <a href="index.html" class="logo">TRÁNS-ITO MARICA</a>
  <a href="obra.html">OBRA</a>
  <a href="contacto.html">CONTACTO</a>
</nav>
```

<hr>

### **Ejemplo 3: abrir el link en otra pestaña**

`href` significa *Hypertext Reference* (referencia de hipertexto). Es un atributo de HTML que se usa dentro de la etiqueta de anclaje `<a>` para definir el destino de un enlace, indicándole al navegador la URL o el archivo al que debe ir al hacer clic.

En mi página de contacto, el Instagram se abre en una pestaña nueva:

```html
<a href="https://www.instagram.com/eskkrbajo/?hl=es" target="_blank">@eskkrbajo</a>
```

`target="_blank"` hace que el enlace se abra en una nueva pestaña.

**Otros dos tipos de enlace que uso**

```html
<a href="mailto:dnny.fc04@gmail.com">dnny.fc04@gmail.com</a>
```

`mailto:` abre el programa de correo con esa dirección.

```html
<a class="boton-descarga" href="poster_paste_up.png" download>DESCARGAR POSTER</a>
```

`download` hace que el navegador descargue el archivo en lugar de abrirlo.

**Concepto clave para recordar:** HTML usa esta estructura para los enlaces.

```html
<a href="direccion">texto del enlace</a>
```

<hr>

### **Ejercicio extra: insertar imágenes en una página**

En la página del manifiesto, el póster se inserta así:

```html
<img src="poster_paste_up.png" alt="Poster Manifiesto">
```

- `src`: ruta de la imagen.
- `alt`: texto alternativo; describe la imagen y es muy importante para la accesibilidad.

</div>

<hr>

<h3 id="mini-sitio">3. Mini sitio (3 páginas conectadas)</h3>

<div class="bloque" markdown="1">

**Objetivo:** pensar en estructura y narrativa.

### **Las páginas**

Mi sitio se compone de cuatro páginas conectadas entre sí con enlaces: `index.html`, `manifiesto.html`, `obra.html` y `contacto.html`.

<details markdown="1">
<summary>Ver código: el body de cada página</summary>

**index.html**

```html
<body>

  <div class="titulo">

    Tráns-ito <a href="manifiesto.html" class="marica">Marica</a>

    <div class="menu-principal">
      <a href="obra.html">OBRA</a>
      <a href="contacto.html">CONTACTO</a>
    </div>

  </div>

</body>
```

**obra.html**

```html
<body>

  <nav class="menu">
    <a class="logo" href="index.html">TRÁNS-ITO MARICA</a>
    <a href="obra.html">Obra</a>
    <a href="contacto.html">Contacto</a>
  </nav>

  <div class="contenido">

    <h1 class="titulo-seccion">Obra</h1>

    <!-- VIDEOARTE -->
    <div class="apartado">
      <p class="apartado-titulo">Videoarte</p>
      <div class="grilla">

        <div class="item"
          data-tipo="video"
          data-src="beauty.mp4"
          data-titulo="Beauty...?"
          data-año="2025"
          data-desc="Video performance inspirado en la performance &quot;Art must be beautiful…&quot; de Marina Abramović. A diferencia de Abramović, este video performance utiliza el maquillaje y el acto repetitivo de maquillarse y desmaquillarse, en protesta del estándar de belleza impuesto por la sociedad."
          onclick="abrirLightbox(this)">
          <video src="beauty.mp4" muted></video>
          <p class="item-titulo">Beauty...?</p>
          <p class="item-año">2025</p>
        </div>

        <div class="item"
          data-tipo="video"
          data-src="Hermosa_Juventud.MOV"
          data-titulo="Hermosa Juventud"
          data-año="2025"
          data-desc="Video performance realizada en conjunto, a inspiración del poema del mismo título, escrito por Gottfried Benn."
          onclick="abrirLightbox(this)">
          <video src="Hermosa_Juventud.MOV" muted></video>
          <p class="item-titulo">Hermosa Juventud</p>
          <p class="item-año">2025</p>
        </div>

      </div>
    </div>

  </div>

  <!-- LIGHTBOX -->
  <div class="lightbox" id="lightbox">
    <button class="lightbox-cerrar" onclick="cerrarLightbox()">✕ cerrar</button>
    <div id="lightbox-media"></div>
    <div class="lightbox-info">
      <h2 id="lightbox-titulo"></h2>
      <p id="lightbox-desc"></p>
    </div>
  </div>

  <!-- (aquí va el <script> que abre y cierra la vista ampliada) -->

</body>
```

**contacto.html**

```html
<body>

  <!-- MENÚ LATERAL -->
  <nav class="menu">
    <a href="index.html" class="logo">TRÁNS-ITO MARICA</a>
    <a href="obra.html">OBRA</a>
    <a href="contacto.html">CONTACTO</a>
  </nav>

  <!-- CONTENIDO -->
  <div class="contenido">

    <h1>CONTACTO</h1>

    <div class="dato">
      <p class="etiqueta">EMAIL</p>
      <p class="valor"><a href="mailto:dnny.fc04@gmail.com">dnny.fc04@gmail.com</a></p>
    </div>

    <div class="dato">
      <p class="etiqueta">INSTAGRAM</p>
      <p class="valor"><a href="https://www.instagram.com/eskkrbajo/?hl=es" target="_blank">@eskkrbajo</a></p>
    </div>

  </div>

</body>
```

**manifiesto.html** (los párrafos del manifiesto y la lista completa de fotos se resumen con comentarios)

```html
<body>

  <!-- MENÚ LATERAL -->
  <nav class="menu">
    <a href="index.html" class="logo">TRÁNS-ITO MARICA</a>
    <a href="obra.html">OBRA</a>
    <a href="contacto.html">CONTACTO</a>
  </nav>

  <!-- LAYOUT: manifiesto + sidebar -->
  <div class="layout">

    <!-- COLUMNA IZQUIERDA -->
    <div class="texto-manifiesto">

      <p> ... </p> <!-- (aquí van los párrafos del manifiesto) -->

      <div class="destacado">
        NUESTRA EXISTENCIA TAMBIÉN ES REALIDAD Y NO PUEDE SER NEGADA.
      </div>

      <p> ... </p>

      <div class="cierre">
        Lxs trans-disidencias no piden permiso.<br>
        Exigen justicia.<br>
        No habrá descanso hasta que exista.
      </div>

      <p class="firma">
        16 de noviembre de 2025 — Santiago, Chile<br>
        Danny Catalán
      </p>

    </div>

    <!-- COLUMNA DERECHA: sidebar -->
    <div class="sidebar">

      <div class="sidebar-bloque">
        <p class="etiqueta">PUBLICACIÓN ORIGINAL</p>
        <a class="link-ig" href="https://www.instagram.com/p/DRIhLn-kvOx/?utm_source=ig_web_copy_link&igsh=MzRlODBiNWFlZA==" target="_blank">
          Ver manifiesto en Instagram →
        </a>
      </div>

      <div class="sidebar-bloque">
        <p class="etiqueta">DESCARGAR MATERIALES</p>
        <img src="poster_paste_up.png" alt="Poster Manifiesto">
        <a class="boton-descarga" href="poster_paste_up.png" download>
          DESCARGAR POSTER
        </a>
        <img src="sticker.png" alt="Sticker Manifiesto">
        <a class="boton-descarga" href="sticker.png" download>
          DESCARGAR STICKER
        </a>
        <img src="stickers.jpg" alt="Stickers lámina">
        <a class="boton-descarga" href="stickers.jpg" download>
          DESCARGAR LÁMINA STICKERS
        </a>
      </div>

    </div>

  </div>

  <!-- GALERÍA DE DISTRIBUCIÓN -->
  <div class="seccion-galeria">
    <span class="etiqueta">DISTRIBUCIÓN — SANTIAGO, 2025</span>

    <div class="galeria">
      <img src="metro.jpg" alt="Metro">
      <img src="metro_2.jpg" alt="Metro 2">
      <!-- ... una imagen por cada foto de distribución (13 en total) -->
    </div>

  </div>

</body>
```

</details>

<hr>

### **Insertar imágenes en las páginas**

En la galería del manifiesto, cada foto es una imagen:

```html
<img src="metro.jpg" alt="Metro">
```

- `src`: archivo de la imagen.
- `alt`: descripción de la imagen.

</div>

<hr>

<h3 id="css-intermedio">4. CSS intermedio (interacción y layout)</h3>

<div class="bloque" markdown="1">

**Objetivo general:** introducir el hover (interacción), entender flexbox (alineación), controlar imágenes y proporciones, y empezar a pensar en un diseño más dinámico.

<hr>

### **Ejercicio 1: efecto hover (interacción)**

**Objetivo:** que los elementos reaccionen al mouse. En mi sitio, los botones de descarga del manifiesto se invierten (fondo negro y texto blanco) al pasar el mouse:

<div style="text-align: center;">
<a href="#css-intermedio" class="e1-boton">DESCARGAR POSTER</a>
</div>

<details markdown="1">
<summary>Ver código: botón de descarga con hover</summary>

```css
.boton-descarga {
  display: block;
  font-size: 11px;
  letter-spacing: 2px;
  color: black;
  text-decoration: none;
  border: 1px solid black;
  padding: 10px 14px;
  margin-bottom: 10px;
  text-align: center;
}

.boton-descarga:hover {
  background-color: black;
  color: white;
}
```

```html
<a class="boton-descarga" href="poster_paste_up.png" download>DESCARGAR POSTER</a>
```

</details>

<hr>

### **Ejercicio 2: flexbox (alineación horizontal)**

**Objetivo:** ordenar elementos en fila. En mi portada, el menú es una fila de enlaces alineados con flexbox:

<div style="display: flex; gap: 40px; justify-content: center;">
<a href="#css-intermedio" style="font-size: 20px; letter-spacing: 3px; color: #999 !important; text-decoration: none;">OBRA</a>
<a href="#css-intermedio" style="font-size: 20px; letter-spacing: 3px; color: #999 !important; text-decoration: none;">CONTACTO</a>
</div>

<details markdown="1">
<summary>Ver código: menú horizontal con flexbox</summary>

```css
.menu-principal {
  display: flex;
  gap: 40px;
  justify-content: center;
  margin-top: 20px;
}

.menu-principal a {
  font-size: 20px;
  letter-spacing: 3px;
  color: #999;
  text-decoration: none;
}

.menu-principal a:hover {
  color: black;
}
```

```html
<div class="menu-principal">
  <a href="obra.html">OBRA</a>
  <a href="contacto.html">CONTACTO</a>
</div>
```

</details>

<hr>

### **Ejercicio 3: flexbox (centrado total)**

**Objetivo:** centrar un elemento en el medio exacto de la pantalla, en horizontal y en vertical. Así centré el título de mi portada (en la demo, dentro de una caja de 200 px de alto):

<div class="e3-pantalla">
<div style="font-size: 28px; text-align: center;">Tráns-ito Marica</div>
</div>

<details markdown="1">
<summary>Ver código: centrado total</summary>

```css
body {
  background-color: white;
  color: black;
  font-family: "Courier New", monospace;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 60px;
}
```

</details>

<hr>

### **Ejercicio 4: imágenes controladas**

**Objetivo:** manejar imágenes sin que se deformen. La galería del manifiesto las ordena en tres columnas y las recorta con `object-fit: cover` para que todas queden iguales:

<div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px;">
<img src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/metro.jpg" alt="Metro" style="width: 100%; height: 280px; object-fit: cover; display: block;">
<img src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/micro.jpg" alt="Micro" style="width: 100%; height: 280px; object-fit: cover; display: block;">
<img src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/popup2.jpg" alt="Pop-up" style="width: 100%; height: 280px; object-fit: cover; display: block;">
</div>

<details markdown="1">
<summary>Ver código: galería de tres columnas</summary>

```css
.galeria {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3 columnas */
  gap: 12px;
}

.galeria img {
  width: 100%;
  height: 280px;
  object-fit: cover;  /* recorta para que queden iguales */
  display: block;
}
```

</details>

</div>

<hr>

<h3 id="mi-sitio-experimental">5. Mi sitio web experimental / portafolio: <a href="https://dannycatalan.github.io/Multimedial/w/index.html">https://dannycatalan.github.io/Multimedial/w/index.html</a></h3>

Mi sitio web es un portafolio experimental, construido solo con HTML y CSS, que lleva por título **"Tráns-ito Marica"**. Mantiene una estética mínima: fondo blanco, texto negro, tipografía Courier New, letras espaciadas y grises solo para lo secundario. Se compone de cuatro páginas conectadas entre sí:

<div class="bloque" markdown="1">

| Página | Contenido |
|---|---|
| `index.html` | Portada con el título, mi nombre y el menú |
| `manifiesto.html` | Manifiesto, materiales descargables y registro de distribución |
| `obra.html` | Mi obra: videoarte y esculturas |
| `contacto.html` | Correo e Instagram personal |

</div>

<hr>

<div class="bloque" markdown="1">

### **¿Por qué el título Tráns-ito Marica?**

El título juega con dos palabras. «Tránsito» por la vivencia propia como identidad Transgénero, una transición personal. Y «Marica» es un insulto que se usa contra las disidencias sexuales y de género, al ponerla en el título subrayada y como vinculo de entrada, me apropio de ella y la convierto en un lugar de orgullo y no de agresión.

<hr>

### **¿Pero por qué «Marica» está destacada?**

En el titulo, la palabra «Marica» es lo único con lo que se puede interactuar: está subrayada y funciona como el enlace que lleva a mi manifiesto. Y esta fue una decisión de diseño deliberada, ya que el manifiesto como tal es un texto de denuncia y exigencia, y queria que este tuviera su propia seccion dentro de la pagina para darle protagonismo.

<span style="font-size: 14px; color: #393838;">El manifiesto lo escribí el 16 de noviembre de 2025. Es un texto de denuncia y exigencia en nombre de lxs trans-disidencias. Además, el manifiesto fue distribuido por las calles, metros y micros que recorren Santiago, en formato de póster y stickers. En la página, el manifiesto va centrado en una columna de lectura y a su derecha hay una barra lateral con el link de la publicación original de Instagram y los materiales descargables.</span>

<hr>

###### **Materiales descargables: póster y stickers**
Para que el manifiesto no se quede solo en la pantalla, la página ofrece tres materiales listos para descargar, imprimir y distribuir.

PÓSTER:

<div style="text-align: center;"> <img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/poster_paste_up.png" alt="Póster del manifiesto" style="width: 250px; max-width: 100%;"> </div>

STICKERS:

<div style="display: flex; justify-content: center; align-items: center; gap: 16px; flex-wrap: wrap;"> <img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/sticker.png" alt="Sticker del manifiesto" style="width: 250px; height: 330px; object-fit: contain; max-width: 100%;"> <img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/stickers.jpg" alt="Lámina de stickers" style="width: 250px; height: 330px; object-fit: contain; max-width: 100%;"> </div>

<hr>

### **Distribución en la ciudad**

Debajo del manifiesto, hay una galería de tres columnas que registra dónde se pegaron los materiales: metro, micros, paraderos, bancas, postes. Estas son dos fotos de ejemplo de los stickers.

<div style="display: flex; justify-content: center; align-items: center; gap: 16px; flex-wrap: wrap;"> <img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/metro.jpg" alt="Distribución en el metro" style="width: 250px; height: 330px; object-fit: cover; max-width: 100%;"> <img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/micro.jpg" alt="Distribución en micros" style="width: 250px; height: 330px; object-fit: cover; max-width: 100%;"> </div>

</div>

<hr>

### **La obra:**

<div class="bloque" markdown="1">

La página **Obra** reúne mi trabajo artístico en dos apartados: **Videoarte** y **Esculturas**. Cada pieza aparece como una miniatura de tres columnas, con su título y su año. Las miniaturas se ven desenfocadas y se aclaran al pasar el cursor, como si la obra se fuera revelando.

Al hacer clic en una pieza se abre una vista ampliada sobre fondo blanco con su título, su año y una breve descripción. Los videos se reproducen directamente. En las esculturas se abre una línea de tiempo de fotos que se recorre moviendo el cursor de izquierda a derecha. Se cierra con el botón «cerrar» o con la tecla Esc.

</div>

<hr>

### **Videoarte**

<div class="bloque" markdown="1">

**Beauty...? (2025).** Video performance inspirado en la performance *"Art must be beautiful…"* de Marina Abramović. A diferencia de Abramović, utiliza el maquillaje y el acto repetitivo de maquillarse y desmaquillarse, en protesta del estándar de belleza impuesto por la sociedad.

**Hermosa Juventud (2025).** Video performance realizada en conjunto, inspirada en el poema del mismo título, escrito por Gottfried Benn.

</div>

<hr>

### **Esculturas**

<div class="bloque" markdown="1">

**Serie: Ensamblajes (2025).** Escultura inspirada en la obra *Bichos*, de Lygia Clark. Parte de una forma muy experimental: evita la solución rápida de la soldadura para llegar al ensamble, y logra así un resultado que varía según cómo se arme.

<div style="text-align: center;"> <img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/ensamblaje7.jpg" alt="Serie Ensamblajes" style="width: 250px; max-width: 100%;"> </div>

**POP-UP (2025-2026).** Obra aún en proceso. Nace de la duda de cómo transformar el pop-up, o ingeniería del papel, en una escultura: cómo un mecanismo simple de cortar y doblar papel puede convertirse en escultura al variar su materialidad y su técnica.

<div style="text-align: center;"> <img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/popup2.jpg" alt="POP-UP" style="width: 250px; max-width: 100%;"> </div>

</div>

<p align="center" style="letter-spacing: 6px;">✮ ⋆ ˚｡𖦹 ⋆｡°✩</p>

## UNIDAD II.  <br>

<h3 id="programacion-visual">Programación visual creativa basada en nodos</h3>

<h3 id="touchdesigner">1. Introducción a TouchDesigner</h3>

<div class="bloque" markdown="1">

**Objetivos**

- Entender qué es TouchDesigner y sus aplicaciones
- Conocer la interfaz y navegación básica
- Crear el primer proyecto

**¿Qué es TouchDesigner?** Es un lenguaje de programación visual basado en nodos para crear contenido multimedia interactivo en tiempo real. Lo desarrolla la empresa Derivative, de Toronto, y lo usan artistas, programadores, diseñadores y codificadores creativos para crear performances, instalaciones y obras multimedia. [1](https://en.wikipedia.org/wiki/TouchDesigner)

<div style="text-align: center;">
<a href="https://derivative.ca/" target="_blank"><img src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/logo_touchdesigner.png" alt="Logo de TouchDesigner" style="width: 150px; max-width: 100%; background: transparent !important;"></a>
</div>

</div>

<hr>

<h3 id="lsystem">2. Ejercicio LSystem</h3>

<div class="bloque" markdown="1">

El nodo «Lsystem» implementa los sistemas L (sistemas de Lindenmayer, por Aristid Lindenmayer, 1925-1989), que permiten definir formas complejas mediante iteración. Una cadena inicial de caracteres se evalúa una y otra vez según unas reglas, y cada resultado se convierte en la base de la siguiente iteración, lo que da la impresión de crecimiento. Sirven para crear objetos orgánicos como árboles, plantas o flores, y objetos ramificados como rayos o copos de nieve. [2](https://derivative.ca/UserGuide/LSystem_SOP)

<div style="text-align: center;">
<!-- Aquí va tu imagen o GIF del ejercicio LSystem -->
<img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/Lsystem.png" alt="Ejercicio LSystem" style="width: 350px; max-width: 100%;"> 
<img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/Lsystem_resultado.png" alt="Ejercicio LSystem" style="width: 350px; max-width: 100%;">
</div>

**Mi trabajo:** Realmente no se que decir de este trabajo, en general los proyectos de TouchDesigner fueron una pelea constante ya que no agarre nunca el ritmo del programa :(

</div>

<hr>

<h3 id="point">3. Ejercicio Point</h3>

<div class="bloque" markdown="1">

El ejercicio Point, o nube de puntos (Point Cloud), consiste en transformar una imagen o video 2D en un conjunto de puntos individuales en el espacio. En TouchDesigner se logra leyendo el color y el brillo de cada píxel y convirtiéndolos en coordenadas de posición, de modo que la imagen se puede deformar, desplazar y animar en tiempo real como si fuera una estructura de partículas.

<div style="text-align: center;">
<!-- Aquí va tu imagen o GIF del ejercicio Point -->
<img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/point.png" alt="Ejercicio Point" style="width: 350px; max-width: 100%;">
</div>

**Mi trabajo:** Lo mismo que antes, muchos problemas con el programa.

</div>

<hr>

<h3 id="comfyai">4. Uso ComfyUI</h3>

<div class="bloque" markdown="1">

**¿Qué es ComfyUI?** Es una interfaz de código abierto basada en nodos para crear flujos de trabajo de inteligencia artificial generativa. Permite generar y editar imágenes, video, audio y 3D conectando bloques visuales, en lugar de depender de menús cerrados.

**Características principales**

1. **Sistema de nodos:** cada nodo cumple una función específica y se conecta a otros para armar procesos repetibles.
2. **Ejecución local o en la nube:** funciona de forma gratuita y sin conexión en hardware propio, o mediante servicios en la nube y APIs.
3. **Amplia compatibilidad:** soporta modelos abiertos y comerciales.

<div style="text-align: center;">
<a href="https://comfy.org/" target="_blank"><img src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/logo_comfyui.png" alt="Logo de ComfyUI" style="width: 150px; max-width: 100%; background: transparent !important;"></a>
</div>

</div>

<hr>

<div class="bloque" markdown="1">

### **Mi trabajo con ComfyUI**

Realmente tuve muchos inconvenientes con el prompt que estaba usando para mi proyecto: las imágenes no salían como yo esperaba y me terminé aburriendo :( <br>
No realicé el trabajo.

</div>

<hr>

<h3 id="ejercicio-final">5. Ejercicio Final</h3>

<div class="bloque" markdown="1">

### **Resumen de la obra**

Esta obra es una instalación interactiva de visión por computador en tiempo real. Usa la cámara y un sistema de detección facial para leer el rostro del espectador: mide diez rasgos morfológicos que entran en los cánones binarios de género, los califica y entrega una categoría final, «Hombre» o «Mujer». Luego el sistema comienza a fallar a propósito: los rasgos dejan de ser números y se transforman en flores, nombradas con su nombre científico pero presentado como un código ilegible. Junto al fallo se inicia un glitch y las flores aparecen poco a poco hasta cubrir todo el rostro, formando un ramo floral donde antes estaba el rostro. El espectador no elige ni controla nada.

</div>

<hr>

<div class="bloque" markdown="1">

### **Propuesta conceptual**

La obra parte de una duda: ¿qué ocurre cuando una máquina decide quién eres a partir de tu rostro? Los sistemas de detección facial que asignan género según la morfología no tienen base científica, pero funcionan con apariencia de objetividad. La obra imita ese mecanismo para exhibirlo.

Se apoya en la **Ecología Queer**, que cuestiona la idea de una naturaleza ordenada en categorías binarias y normativas. La taxonomía botánica clasifica y nombra seres vivos con un lenguaje científico que se presenta como neutral, igual que el sistema clasifica rostros. Sin embargo, la naturaleza desborda esas clasificaciones: muchas flores reúnen órganos masculinos y femeninos en un mismo cuerpo, y las especies se cruzan y dan origen a híbridos.

Por eso el nombre científico se vuelve ilegible: el lenguaje que clasifica pierde su capacidad de nombrar. El rostro, antes medido y calificado, se transforma en un ramo que ninguna categoría logra contener. Así, la obra representa la identidad trans a través de un cuerpo floral híbrido y múltiple. El espectador solo observa cómo el sistema que lo clasifica pierde su autoridad.

</div>


<hr>

<div class="bloque" markdown="1">

### **Del plan inicial al código**

Este proyecto estaba pensado para hacerse en TouchDesigner usando MediaPipe, pero mi computador no lograba ejecutarlo. Mi profesor me enseñó entonces a hacerlo con código en Python, que fui editando en VS Code y que se ejecuta desde Windows PowerShell.

**Herramientas**

- **Python**, el lenguaje del proyecto.
- **VS Code**, donde escribí y edité el código.
- **Windows PowerShell**, desde donde se ejecuta.
- **OpenCV**, para la cámara, el dibujo y los efectos de glitch.
- **MediaPipe Face Mesh**, que detecta el rostro y entrega sus puntos de referencia (*landmarks*).
- **NumPy y Pillow**, para el cálculo y el texto del panel.

**Cómo abrirlo en PowerShell**

1. Abre Windows PowerShell.
2. Escribe `cd ` (con un espacio) y **arrastra a la ventana la carpeta del proyecto**. En esa carpeta están `proyecto.py` y la carpeta `flores`, con las imágenes de las flores en formato PNG. Al soltarla se escribe sola la ruta de la carpeta. Presiona Enter para entrar en ella.
3. Ya dentro de la carpeta, llama primero a las flores, para que PowerShell las detecte y el programa pueda usarlas:

```
python "flores.py"
```

4. Luego, de la misma forma, abre el proyecto:

```
python "proyecto.py"
```

5. Se abre la ventana «Reflejo Indefinido». Se cierra con la tecla `q`.

</div>

<hr>

<div class="bloque" markdown="1">

### **El código base: deeprace.py**

Partí de un código base, `deeprace.py`. Abre la cámara y, usando la librería DeepFace, analiza en segundo plano los rostros que encuentra: dibuja un rectángulo verde alrededor de cada uno y muestra encima texto con la edad estimada, el género que predice y descripciones de color de piel, cabello y ojos tomadas de los píxeles.

De ahí conservé la estructura: la cámara en tiempo real, el rectángulo verde sobre el rostro y la salida con la tecla `q`. El análisis lo reemplacé utilizando `Claude.ai`.

Al utilizar una IA de apoyo para editar el código me resultó un poco más fácil llegar al resultado que esperaba: con indicaciones breves y por partes, el proyecto avanzaba.

</div>

<hr>

<div class="bloque" markdown="1">

### **Mi trabajo: cómo funciona `proyecto.py`**

El programa detecta hasta **3 rostros a la vez**, y cada espectador tiene su propio cronómetro. Todo ocurre en fases:

1. **Detección (18 s).** Un rectángulo verde marca el rostro.
2. **Lectura (18 s).** Aparece el panel «Cálculo morfológico» y va revelando uno a uno los diez puntajes, que cuentan de forma gradual hasta su valor.
3. **Categoría.** Con el promedio de los diez puntajes el sistema asigna solo dos categorías, «HOMBRE» o «MUJER», y la muestra sobre el rectángulo verde.
4. **Fallo.** Tras unos segundos de calma, el sistema empieza a fallar por zonas (ojo, boca, pómulo, ceja y mentón) en un orden distinto para cada persona, con manchas de glitch en lugares al azar. Los puntajes se degradan en símbolos (`+ = @ % & $ ? !`) y se reemplazan poco a poco por el nombre científico de una flor, que también se vuelve ilegible.
5. **Ramo.** Imágenes de flores aparecen con un fundido suave, una a una, hasta cubrir por completo el recuadro del rostro.
6. **Colapso.** Al final, franjas de glitch rodean el recuadro junto al ramo de flores, cubriendo a su vez la categoría asignada por la máquina.

Casi todo es aleatorio: el orden de las zonas, los tiempos, las duraciones, las flores asignadas a cada rasgo, las manchas y el momento en que aparecen las flores. Por eso cada espectador vive una versión distinta.

</div>

<hr>

<div class="bloque" markdown="1">

### **Los diez puntajes**

Cada rasgo se calcula a partir de proporciones entre puntos del rostro y se transforma en una escala de 0 % a 100 %, de «hombre» a «mujer». Los límites son arbitrarios, igual que en los sistemas reales.

| Rasgo | Qué se mide |
|---|---|
| Cejas | Distancia entre ceja y ojo, y arqueo de la ceja |
| Cresta | Brillo de la zona sobre la ceja comparado con la frente |
| Ojos | Relación entre alto y ancho del ojo |
| Nariz | Ancho respecto al largo y respingo de la punta |
| Pómulos | Diferencia entre el ancho del rostro y de la mandíbula |
| Mandíbula | Ancho de la mandíbula respecto al rostro |
| Barbilla | Ancho de la barbilla respecto a la mandíbula |
| Labios | Grosor de los labios y largo del surco bajo la nariz |
| Piel | Textura de la zona de la mandíbula |
| Frente | Altura de la frente respecto al rostro |

<details markdown="1">
<summary>Ver código: cálculo de puntajes y categoría</summary>

```python
def calcular_puntajes(frame, pts, alto_cara):
    """Devuelve los 10 puntajes en el orden en que se van a 'leer' en pantalla."""
    return {
        "cejas":     score_cejas(pts, alto_cara),
        "cresta":    score_cresta_supraorbitaria(frame, pts),
        "ojos":      score_ojos(pts),
        "nariz":     score_nariz(pts, alto_cara),
        "pomulos":   score_pomulos(pts),
        "mandibula": score_mandibula(pts),
        "barbilla":  score_barbilla(pts),
        "labios":    score_labios(pts, alto_cara),
        "piel":      score_piel(frame, pts),
        "frente":    score_frente(pts, alto_cara),
    }

def determinar_categoria(promedio, dispersion):
    """Asigna solo dos categorías, según el promedio de los 10 rasgos
    (corrido por SESGO_CATEGORIA para calibrar el punto de corte)."""
    return "MUJER" if (promedio - SESGO_CATEGORIA) > 0 else "HOMBRE"
```

</details>

</div>

<hr>

<div class="bloque" markdown="1">

### **Las flores**

A cada rasgo se le sortea una flor distinta, entre estas doce:

| Flor | Nombre científico |
|---|---|
| Rosa | *Rosa x hybrida* |
| Girasol | *Helianthus annuus* |
| Hortensia | *Hydrangea macrophylla* |
| Narciso | *Narcissus pseudonarcissus* |
| Lirio | *Lilium longiflorum* |
| Clavel | *Dianthus caryophyllus* |
| Amapola | *Papaver rhoeas* |
| Cala | *Zantedeschia aethiopica* |
| Pensamiento | *Viola wittrockiana* |
| Crisantemo | *Chrysanthemum x morifolium* |
| Azucena | *Lilium candidum* |
| Gerbera | *Gerbera jamesonii* |

Cada nombre científico se transforma en un código: las vocales siempre se cambian por un símbolo y algunas consonantes también, de modo que el nombre se va deteriorando hasta quedar ilegible. Las imágenes de las flores son PNG con fondo transparente, guardados en la carpeta `flores`.

Las imágenes de las flores se realizaron a partir de un prompt en Google Flow y luego se pasaron a PNG con una página web. Este es el prompt que usé para la rosa:

> *Botanical watercolor painting of a single classic red rose flower head in full bloom, viewed strictly from directly above, top-down view, isolated on a pure white background, no stem, no leaves, detailed delicate brushstrokes.*

<div style="text-align: center;">
<img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/rosa.png" alt="Rosa generada con Google Flow" style="width: 250px; max-width: 100%;">
</div>

<details markdown="1">
<summary>Ver código: plan de fallo aleatorio</summary>

```python
def crear_plan_fallo():
    """Sortea cómo va a fallar el lector para UNA persona. Se llama una vez al asignar la
    categoría. Nada se repite: orden de zonas, esperas, duraciones, forma de la curva,
    manchas de glitch en lugares al azar y el momento en que arrancan las flores."""
    zonas = ZONA_ORDEN[:]
    random.shuffle(zonas)
    eventos = {}
    t = random.uniform(0.0, FALLO_ENTRE_ZONAS[1])
    for z in zonas:
        eventos[z] = {"inicio": t,
                      "duracion": random.uniform(*FALLO_DURACION_ZONA),
                      "curva": random.uniform(0.6, 1.8)}      
        t += random.uniform(*FALLO_ENTRE_ZONAS)
    ultimo_inicio = max(e["inicio"] for e in eventos.values())

    parches = []
    for _ in range(random.randint(*FALLO_PARCHES)):
        parches.append({
            "dx": random.uniform(-0.40, 0.40), "dy": random.uniform(-0.50, 0.50),   
            "w": random.uniform(0.12, 0.34), "h": random.uniform(0.05, 0.18),       
            "inicio": random.uniform(0.0, ultimo_inicio + 2.0),
            "duracion": random.uniform(4.0, 10.0),
            "curva": random.uniform(0.6, 1.8),
        })

    inicio_flores = max(e["inicio"] + 0.5 * e["duracion"] for e in eventos.values())
    return {"zonas": eventos, "parches": parches, "inicio_flores": inicio_flores}
```

</details>

</div>

<hr>

<div class="bloque" markdown="1">

### **Resultados:**

<div style="text-align: center;">
<img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/cuadro_de_calculo.png" alt="Reflejo Indefinido: panel de lectura" style="width: 350px; max-width: 100%;">
<img class="zoom" src="https://raw.githubusercontent.com/DannyCatalan/Multimedial/refs/heads/main/img/resultado_final.png" alt="Reflejo Indefinido: glitch y ramo de flores" style="width: 350px; max-width: 100%;">
</div>

</div>
