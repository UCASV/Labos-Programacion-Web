# Labos-Programacion-Web

Practicas de laboratorio (Programacion web)

# Preguntas

## Ejercicio 2: Parte 7

### ¿Hay cambios en la visualización del sitio web? Si la respuesta es negativa, piense un momento ¿Para qué sirven las etiquetas meta?

Las etiquetas meta no cambian la apariencia visual de una pagina web. Su proposito principal es proporcionar informacion adicional sobre el documento para los navegadores y los motores de busqueda.

Cuando agregas las etiquetas meta al archivo etiquetas_texto.html en el ejercicio, no veras ningun cambio en la pagina en tu navegador. Esto se debe a que las etiquetas meta se incluyen en la seccion <head>, que no es visible en el navegador del cliente, con la excepcion del titulo de la pagina.

En resumen, las etiquetas meta se utilizan para describir el contenido de la pagina, como las palabras clave (keywords), la descripcion de la pagina (description) y el autor (author). Los motores de busqueda, por ejemplo, pueden usar esta informacion para comprender y clasificar tu pagina en los resultados de busqueda.


## Ejercicio 3: Parte 9
## ¿Qué pasaría si la imagen esta guardada en la misma carpeta de la página web? ¿Y si está en una carpeta superior? 
La ruta en el atributo src le dice al navegador donde encontrar la imagen.

Si la imagen esta en la misma carpeta que el archivo HTML, la ruta es solo el nombre del archivo (imagen.jpg).
Si la imagen esta en una subcarpeta, debes incluir el nombre de la carpeta (imagenes/imagen.jpg).
Si esta en una carpeta superior, se usan dos puntos y una barra para retroceder un nivel (../imagen.jpg)