## Corrupción de los link de imágenes.
Cuando se implemento los métodos de obtención de el link para los posters de las películas y series, aveces se corrompía o se sacaba mal el link del html, por cortar la conexión al server de la imagen, esto se resolvía re filtrando la información del link y no quitando el Internet en medio proceso.
## No aparecen las imágenes.
Cuando se corrompe la link de la imagen no se podía ver en la interfaz grafica, así que se ponía en blanco en el botón donde se debía ver.
## Recargo de información.
Cada vez que se seleccionaba un botón de paginacion, para la pagina siguiente o la anterior, esta recargaba el vector y llamaba al método de la obtención de datos del csv,  para cargarlo en el centro del vector en vez de sacar la información de los extremos de este, esto se resolvió filtrando, en cada botón si el pivote+1 o pivote-1, es igual al valor del botón donde se esta clickeando.  