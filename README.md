# IFCT45 · Competencias digitales básicas

Recursos interactivos de la especialidad formativa **IFCT45**
(60 horas, familia Informática y comunicaciones, área Sistemas y
telemática). Los códigos QR del libro llevan a estas páginas:

| Código | Tipo | Recurso |
|---|---|---|
| U1-01 | Ejecuta | Cuaderno de la unidad: contraseñas, archivos, metadatos y correo |
| U1-02 | Compruébalo | Test de la unidad: competencias digitales básicas |

Web: <https://digital-formacion.github.io/ifct45/>

## Cómo funciona el cuaderno

El cuaderno se abre en **JupyterLite** y se ejecuta en el navegador con
Python 3.14 (Pyodide) y Pillow, sin instalar nada. Permite practicar lo
que el libro hace en la terminal: medir la fuerza de una contraseña,
reconocer un archivo por sus primeros bytes, leer y quitar los
metadatos EXIF de una foto, analizar un canal RSS y las cabeceras de un
correo fraudulento, comprobar huellas SHA-256 y calcular códigos de
doble factor. Cada apartado termina con una comprobación contra las
cifras del libro.

En un ordenador funciona igual con Jupyter, Python 3.14 y
`pip install -r requirements.txt`.

## Estructura

- `contenido/notebooks/u1/`: el cuaderno y su carpeta `datos/`.
- `contenido/tests/`: preguntas del test de autoevaluación.
- `recursos.csv`: código, tipo, título y destino de cada recurso.
- `herramientas/construir.py`: genera la web en `_site/`; con
  `--sin-lab --libro main.tex` regenera el bloque de recursos del libro.
- `.github/workflows/pages.yml`: ejecuta el cuaderno con Python 3.14 y
  publica la web en GitHub Pages.

## Datos

`rss.xml` (canal de novedades), `sospechoso.eml` (mensaje fraudulento de
ejemplo) y `escaparate.jpg` (imagen sintética con metadatos EXIF):
datos ficticios de la papelería El Drago generados para el libro con
semilla fija, publicados con licencia CC0. Los dominios `drago.test` y
`.example` están reservados para pruebas y no existen en internet.

## Aviso

Este sitio no es un sitio oficial de ningún organismo público. No usa
cookies ni recoge, guarda o envía ningún dato: el test se corrige en el
propio navegador y el cuaderno trabaja solo en la memoria de la
pestaña.
