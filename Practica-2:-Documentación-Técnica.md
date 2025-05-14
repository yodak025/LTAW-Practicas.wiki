# Documentación Técnica
## Objetivos
La [práctica 2](https://github.com/yodak025/LTAW-Practicas/wiki/Pr%C3%A1ctica-2:-Funcionalidad-de-AI%E2%80%90Scribe) tiene por objetivo implementar un backend que de servicio a la tienda de documentos del proyecto [AI-Scribe](https://github.com/yodak025/LTAW-Practicas/wiki/AI%E2%80%90Scribe). Se ha buscado implementar todos los sistemas de forma explícita, sin utilizar herramientas de alto nivel como Express y Next. Por tanto, se ha implementado un sistema de Server Side Rendering casero, un sistema de comunicaciones HTTP con la API de un LLM y un servidor complejo que atiende peticiones HTTP de usuario y AJAX.

## Estructura e Implementación 
El proyecto presenta la siguiente estructura:

    P2/
    │
    ├── tienda.js                     # Punto de entrada principal del servidor
    ├── package.json                  # Configuración de dependencias
    ├── babel.config.json             # Configuración de Babel
    │
    ├── client/                       # Código del cliente
    │   └── hydrateApp.jsx            # Hidratación de la aplicación React
    │
    ├── components/                   # Componentes React
    │   ├── App.jsx                   # Componente principal
    │   ├── FrontImg.jsx              # Imagen de portada
    │   │
    │   ├── Category/                 # Componentes para categorías
    │   │   ├── Arrow.jsx
    │   │   └── Category.jsx
    │   │
    │   ├── Contents/                 # Páginas de contenido
    │   │   ├── Error404.jsx
    │   │   ├── Login.jsx
    │   │   ├── MyDocuments.jsx       # Vista de documentos del usuario
    │   │   ├── ProcessOrder.jsx      # Procesamiento de pedidos
    │   │   ├── ProductPage.jsx
    │   │   └── Products.jsx          # Listado de productos
    │   │
    │   ├── Document/
    │   │   └── Document.jsx          # Visualización de documentos
    │   │
    │   ├── Forms/                    # Formularios
    │   ├── Layout/                   # Estructura de la página
    │   ├── Nav/                      # Navegación
    │   └── Product/                  # Componentes de producto
    │
    └── server/                       # Código del servidor
       ├── classJsonRusticDatabase.js    # Gestión de base de datos JSON
       ├── classRequestAnalyser.js       # Análisis de peticiones HTTP
       ├── classResponsePacker.js        # Empaquetado de respuestas
       ├── logs.js                       # Sistema de logs
       ├── rusticServerSideRendering.jsx # Renderizado del lado del servidor
       ├── tienda.json                   # Base de datos en formato JSON
       │
       ├── document-generation/          # Generación de documentos
       │   └── generateWorkRelatedDocuments.js
       │
       └── public/                       # Archivos estáticos
            ├── template.html             # Plantilla HTML principal
            └── styles/                   # Estilos CSS
            

### `tienda.js`
Ahora, es un servidor dinámico. Supone el centro de control del servidor. Se encarga de desencadenar todas las acciones necesarias, mediante las siguientes clases de apoyo:
- **RequestAnalyzer**: Analiza las peticiones y almacena en su estado las características que determinarán las acciones siguientes.
- **JsonRusticDatabase**: Maneja la lectura y escritura de la base de datos `tienda.js`. 
- **ResponsePacker**: Asiste el proceso de generar las respuestas HTTP.

### SSR y `components/`
Ahora, la carpeta de components no se ubica dentro del cliente. Esto es deliberado, pues tanto el cliente como el servidor tienen que tener acceso a los componentes para el Server Side Rendering. La función `renderPage` genera páginas al vuelo, como se especifica en la práctica. El funcionamiento es el siguiente:
1. `renderPage` *ensambla* la web correspondiente mediante App.jsx, que monta los elementos correspondientes a partir de las props introducidas y devuelve un elemento resultante con toda la web. 
2. `renderPage` se ocupa de convertir el objeto de react a HTML y lo inyecta en la plantilla `template.html`. Incluye también los estilos necesarios.
3. El producto de esto es, por tanto, una web estática que no presenta la reactividad esperada. Por esto es necesario crear un script que otorgue estas características a la página. En la práctica anterior se servían páginas HTML que requerían un script con el código de react empaquetado. Ahora, sucede algo parecido. Es necesario crear un script de *hidratación* que permita a la web modificar su estado ante la interacción del usuario. Para esto, se crea el script `hydrateApp.jsx` . Como su nombre indica, se encarga de hidratar un único componente, el componente definido en `App.jsx`, el que nos ha permitido *ensamblar* la web. Esto permite que todas las web generadas al vuelo puedan funcionar con un mismo script de hidratación.
4. Pero claro, para poder utilizar el componente `<App />`, será necesario caracterizarlo con las props que hemos utilizado antes. Por esto, en el HTML generado al vuelo, se incluyen las props y se asignan como propiedad de `window`, dentro de una etiqueta `<script>` . Dentro del script de hidratación, se llama a esta propiedad y se obtienen las props. 
5. Esto es todo muy bonito, pero ningún navegador entiende JSX. Por eso, es necesario transpilar y empaquetar el hidratador. De este proceso resulta el archivo bundle.js, que contiene todo lo necesario para que el navegador haga funcionar nuestras páginas generadas al vuelo con SSR. Por tanto, el HTML solicita este script al servidor.

Debo mencionar que esta parte ha sido muy bella, que he aprendido una barbaridad, pero también que ha sido terriblemente doloroso. En el proceso de pegarme cabezazos contra la pared, di con [este vídeo](https://www.youtube.com/watch?v=f01dheEMMew), que explica el proceso de una forma mucho más simple y agradable a la vista.
 
### `document-generation/`
Los documentos son generados de la siguiente forma:
1. Al recibir un formulario con la información del documento en el cuerpo de una petición POST en formato JSON, el servidor guarda el formulario en la propiedad carrito asociada al usuario. En la respuesta actualiza la cookie de carrito con el nombre del nuevo documento del que se tiene formulario registrado.
2. El usuario puede modificar el estado del carrito. Al recibir la orden de tramitar pedido, el servidor recurre al carrito que tiene almacenado en la base de datos y, para cada formulario, ejecuta la función `documentGenerationRequest`.
3. Al recibir la información de un formulario en formato JSON, la función `documentGenerationRequest` llama a una función específica para generar el documento según el tipo, con el contenido del formulario JSON parseado como argumento.
4. Esta función genera uno o varios prompts basados en la información del formulario, e inicia un diálogo HTTP con la API del LLM. Para manejar la conexión se utilizan diversas funciones incluidas en `documentGenerationUtils.js`.
5. Tras esto, la función genera el contenido del documento en un formato propio y retorna.
6. Tras la generación de todos los documentos, se añade a la base de datos el contenido de todos los documentos del pedido dentro de un nuevo pedido. 

#### Sobre la API
Realmente, el programa es bastante aséptico con respecto a esta API. Es necesario que el LLM permita mensajes de tipo OpenAI. Por lo que he podido ver, parece que se está volviendo un standard en un contexto de LLMs modernos (si es que tiene sentido hablar de moderno-antiguo al referirse a una tecnología que avanza tan deprisa). Para poder realizar pruebas sin necesidad de una API, he dejado una API Key que no está asociada a ningún dato sensible. La API pertenece al servicio [OpenRouter](https://openrouter.ai/). He utilizado el modelo Llama3.3 en su versión free debido a que, durante el desarrollo, estuve trabajando con una versión cuantizada de Llama3.1 desplegada en mi equipo local mediante [LMStudio](https://lmstudio.ai/), y soy un nostálgico. La idea es que esta parte de la aplicación sea ampliamente modificable. Dentro de OpenRouter hay diversidad de modelos free. La API Key que he proporcionado debería permitir el uso de otros modelos, pero no se cuanto tiempo durará activa. En el script `documentGenerationUtils.js` se puede modificar la API, la API Key y el modelo fácilmente. 

### `logs.js`
Soy consciente de que este proyecto es un poco majadería, por lo que considero elemental poner las cosas fáciles a quien desee probarlo. A veces la presentación resulta más importante que la implementación. Por eso, he implementado un sistema de logs con la librería colors. A continuación detallo el código de colores utilizado
- Fondos de colores para base de datos
- Morado para estilos
- Amarillo para scripts
- Verde para HTML generados al vuelo
- Rojo para el error 404
- Cyan para las peticiones AJAX
- Azul para la generación de documentos.
Se ha buscado un compromiso entre claridad, estética, semántica de color y logs que realmente describan lo que está ocurriendo. 

### Sobre `npm` y como meterle mano a esto
Tenemos un script de desarrollo
    npm run dev
Pero hace lo mismo que el script de arranque definido en el [Manual de Usuario](https://github.com/yodak025/LTAW-Practicas/wiki/Pr%C3%A1ctica-2:-Manual-de-Usuario).

Para la transpilación del hidratador, se debe ejecutar el siguiente script
   npm run build

He creado un script que ejecuta ambos para mayor comodidad
   npm run dev+build

Debo apuntar que para todas estas ejecuciones no se está usando Node.js vanilla. Para que nuestro servidor pueda entender el código JSX, utilizo una serie de librerías de babel. 

## Tecnologías Implicadas
- Servidor Web con Node.js + Babel sin utilizar Express. 
- Frontend Web utilizando React.js para generar los componentes. 
- Ha sido necesario utilizar npm para instalar Babel.

## Mejoras.
A continuación, se enuncian las mejoras implementadas sobre las especificaciones de la práctica.
- Logs de colores MUY bonitos.
- Sistema de temas de color para personalizar el estilo de la página web. 
- Exploración de la tecnología React.js desde el lado del servidor para generar páginas web al vuelo con SSR. 
- Generación de documentos mediante la API de un LLM.
- Registro de usuarios.
- Sistema de modificación de carrito
- Sistema de cerrado de sesión
- Página *Mis Documentos* con todos los documentos generados por el usuario


## Información relevante. 
### Server Side Rendering 
El Server Side Rendering (SSR) es una técnica de renderizado web en la que el servidor genera el HTML completo de una página antes de enviarlo al navegador del usuario. Esto significa que el contenido se procesa en el servidor y se entrega listo para mostrarse, lo que mejora el tiempo de carga inicial y la indexación por motores de búsqueda. SSR se utiliza comúnmente en aplicaciones web que necesitan buen rendimiento, optimización SEO o mostrar contenido dinámico desde el inicio, y puede combinarse con técnicas de renderizado en cliente para mejorar la experiencia del usuario. 

En el caso de React, consiste en la generación de una página estática que solicita un script de hidratación. Este script permite que la página sea reactiva.


### ¿Por qué *Rustic*?
Se trata de una pequeña tradición en mi código. Todo comienza en mi proyecto [Rustic Streamer](https://github.com/yodak025/RusticStreamer). Decidí implementar las funcionalidades del protocolo SIP mediante una serie de clases que bauticé como Rustic dada la naturaleza cutre, incluso bruta del funcionamiento de las mismas. Desde entonces, las clases Rustic son una parte innegociable de mis proyectos. Cuando toca crear una base de datos en un JSON o renderizar el contenido de paginas react en un HTML, si no ando programando con ayuda de un LLM, termina por aparecer alguna que otra clase Rustic. Intento que Rustic no sea sinónimo de spaghetti, sino una forma de programar sin miedo al éxito. Muchas veces no lo consigo JAJAJA.