# Tienda Online
## Introducción
Con motivo de la realización de la [Práctica 1]() y la [Práctica 2](), he concebido un proyecto temático: La Tienda Online. 
### ¿Qué es la Tienda Online?
La Tienda Online es una aplicación web que permite a sus usuarios generar distintos tipos de documentos personalizados. 
### ¿Cómo funciona?
El usuario registrado rellena un formulario con información específica de cada documento. Este formulario es procesado en el servidor, generando una o varias peticiones http a la API de un LLM, con un prompt generado en base al formulario. El servidor procesa la respuesta de la API y genera un documento en formato PDF o HTML y se lo entrega al usuario. 

## Tecnologías Implicadas
- Servidor Web con Node.js vanilla, sin utilizar Express. 
- Frontend Web utilizando React.js para las páginas servidas de forma estática, y HTML + Vanilla JavaScript para las páginas generadas al vuelo.