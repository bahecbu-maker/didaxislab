# Didaxis Lab

Recursos interactivos y gratuitos de matemáticas para la escuela colombiana: trece laboratorios, diez juegos y doce cápsulas de aprendizaje. Son de Héctor Enrique Banquez Buendía y están publicados en <https://didaxislab.com>.

## Cómo se publica

Cloudflare Pages publica esta carpeta tal como está. No hay que instalar ni compilar nada.

- Cada laboratorio, juego y cápsula es un solo archivo HTML. Los estilos, los dibujos, las tipografías y el programa van adentro, y por eso también abre descargado y sin internet.
- Las direcciones van sin `.html`: el archivo `juegos/vigia.html` se abre en `/juegos/vigia`.
- `404.html` es la página que aparece cuando una dirección no existe.
- `_redirects` manda las direcciones viejas a su lugar nuevo.

## Qué hay en cada carpeta

| Carpeta o archivo | Contenido |
| --- | --- |
| `index.html` | Portada, con las rutas por grado, los códigos para incrustar y las citas |
| `recursos/` | Directorio y una carpeta por laboratorio: `index.html` es la ficha, `simulador.html` el laboratorio y `guia-docente.pdf` la guía |
| `juegos/` | Directorio y un archivo por juego. En `mini/` están las vistas previas del directorio |
| `capsulas/` | Directorio, un archivo por cápsula y su imagen para compartir (`-og.png`) |
| `fundamentacion/` | Los tres documentos del proyecto en PDF: la Fundamentación, el marco de los recursos y el de las cápsulas. Conservan siempre el mismo nombre |
| `kit/` | Página del kit sin conexión y sus dos descargas, en `archivos/` |
| `trazo/` | «De un solo trazo»: la historia animada de la línea, su video y el mapa de los 35 recursos |
| `informes/` | Lector de informes: junta los archivos que descargan los estudiantes de una clase |
| `aulas/` | Página para docentes que prueban un recurso, con sus documentos en `archivos/`. No está enlazada ni sale en los buscadores |
| `autor/`, `privacidad/` y `creditos/` | Páginas del proyecto |
| `og/` e `img/` | Imágenes para compartir y fotografías. En `img/juegos/` está el arte de las cartas de la portada |
| `sitemap.xml` y `robots.txt` | Lo que leen los buscadores |
| `CAMBIOS.md` | Qué cambió en cada versión |

## Antes de publicar un cambio

1. **Edita esta copia.** No guardes la página desde el navegador para editarla: Cloudflare le agrega su contador al servirla, y ese código se queda en el archivo.
2. **Cambia la versión en todas partes el mismo día.** El número va en el simulador (etiquetas `citation_`, pie de página y archivos que descarga), la ficha, la guía docente, la portada, el directorio y Zenodo. El kit lleva una copia de cada recurso: hasta que se rehaga, sigue con la versión anterior.
3. **Actualiza la huella de seguridad si tocaste un programa.** Las doce cápsulas, las páginas `trazo/`, `informes/` y `aulas/`, y los simuladores de Un instante de velocidad, ¿Vale el paso? y Función Racional solo ejecutan los programas cuya huella `sha256-` está en la línea `Content-Security-Policy`. Si cambias una letra del programa y no la huella, la página abre sin funcionar. Chrome escribe la huella nueva en la consola (F12): cópiala en esa línea.
4. **Revisa la imagen para compartir.** Mide 1200 × 630 píxeles y su nombre está en la etiqueta `og:image`.
5. **Anota la página y la fecha en `sitemap.xml`.** Los simuladores no van ahí, porque su dirección oficial es la ficha.
6. **Cuida lo que guarda el navegador.** El avance de cada cápsula queda en una clave como `didaxis.capsulas.carrera.1.1`. El directorio de cápsulas la lee para mostrar por dónde va el estudiante. Si la cambias en una cápsula, cámbiala también en `capsulas/index.html`.
7. **Escribe el cambio en `CAMBIOS.md`.**

## Los tres documentos

La sección «Fundamentación» de `index.html` muestra las tres portadas como un solo dibujo. Cuando cambie un documento, reemplaza el PDF con el mismo nombre y actualiza en `index.html` la versión, las páginas, el peso y la cita, que está en la lista `CITAS`. Después deposítalo en Zenodo como versión nueva.

## La línea viva

La línea que subraya el título de la portada y la página `trazo/` usan el mismo motor de dibujo, `var TRAZO`, copiado en los dos archivos. Si cambias una figura, cámbiala en ambos.

- En `index.html`, la lista `FIG` tiene el grado, el recurso, el enlace y la pregunta de cada figura.
- En `trazo/index.html`, `PASOS` tiene la historia: el subtítulo `t`, lo que lee la voz `v`, los segundos `d` y las notas `s`.
- `MAPA` tiene los 35 recursos: el tipo (`l`, `j` o `c`), el nombre, el primer grado, el último y el enlace. **Cuando publiques un recurso, agrégalo ahí** y cambia el 35 en la portada.
- `/trazo/#mapa` abre el mapa y `/trazo/#7` abre la figura de 7.º. Sirve con cualquier grado, de 3 a 11.
- `trazo/index.html` tiene huella de seguridad: si cambias algo del programa, actualízala. El video no cambia solo: si cambias la historia, vuelve a grabarlo o quita su enlace.

## Las cartas de la portada

La sección de juegos de `index.html` es una mano de diez cartas. Todo está en ese archivo, al final, en `<script id="juegos-mesa">`:

- `F` tiene los textos: la pregunta `q`, las tres opciones `o`, cuál es la correcta `ok` (se cuenta desde 0) y la explicación de cada una `r`.
- `J` tiene los dibujos animados de cada escena, en un lienzo de 480 por 320.
- Cada juego usa dos imágenes de `img/juegos/`: `carta-….webp` en la mano y `mesa-….webp` como fondo.

Si cambias una opción de `F`, cambia también lo que `J` dibuja para ella.

## La máquina de cápsulas

La sección de cápsulas de `index.html` es una máquina con las doce adentro. El programa está al final del archivo, en `<script id="capsulas-maquina">`, y los dibujos de los personajes en `img/capsulas/figuras.json`.

- **Para agregar una cápsula:** una ficha en la lista `CAPS` del programa (título, grado, quién habla, qué dice y la prueba), su figura en `figuras.json` y su casilla en la vitrina, que es la lista `<ol>` de la sección. `CAJA` guarda el recuadro de cada figura.
- **La prueba no dice la respuesta.** Propone una cuenta o un experimento corto. La explicación queda para la cápsula.
- **El color es el grado.** Está en `GRADO` y se repite en la base, la concha y el botón.
- Sin JavaScript, la vitrina enlaza las doce cápsulas. Con «reducir movimiento», la cápsula aparece de una vez.

## El lector de informes

`informes/index.html` lee los `.txt` que descargan las doce cápsulas y los trece laboratorios. Trabaja en el equipo del docente: su política de seguridad no deja que envíe nada.

- **Si cambias lo que dice un informe, revisa el lector.** Reconoce cada recurso por su primera línea y busca frases exactas, como `Estudiante · ` o `Retos completados: `. La lista `RECURSOS`, al comienzo del programa, tiene la primera línea de cada uno, las respuestas correctas y las ideas que se repiten.
- **Para agregar un recurso:** una ficha en `RECURSOS`. Las cápsulas nuevas usan la forma `comun`, que ya está hecha.
- El grupo de ejemplo es inventado y vive en el mismo archivo.
- No lee los juegos. Guardianes del Cero y Guardianes del Claro descargan una tabla `.csv`, que es otro formato.

## Incrustar un recurso

La portada da el código listo para Moodle y Google Sites. También está en cada ficha de laboratorio y en el directorio de cápsulas. El marco de los laboratorios lleva `allow="clipboard-write"`: sin ese permiso, sus botones de copiar no funcionan dentro de otra página.

## Licencia y citas

El contenido se comparte con la licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es). Las tipografías, los programas de otros autores y las imágenes tienen sus propios créditos en <https://didaxislab.com/creditos/>. Cada ficha trae la cita en APA y el DOI cuando el recurso está en Zenodo.

## Contacto

Héctor Enrique Banquez Buendía, hbanquez@didaxislab.com
