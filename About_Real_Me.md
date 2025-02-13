# Seamos sinceros
Todo lo anterior no sirve para conocer a la persona detrás del teclado. Es por esto que he decidido crear esta página, con la idea de que se pueda entender un poco mejor quien soy yo por si pudiese interesar a alguien.

## Soy jodidamente disperso
Me he esforzado por no perder demasiado tiempo con esto pero, como se puede ver, la tentación ha sido demasiado grande. Me gusta tomar el camino largo y complicarme la vida. Confío en que esto me llevará a lugares interesantes pero, muchas veces, el precio es demasiado alto.

## Sobre el precio 
Durante el año pasado, quise llevar al límite varios proyectos. Pero mastiqué más de lo que podía tragar y empecé la casa por el tejado en demasiadas ocasiones. Por eso, pasé por unos meses muy complicados. No hay que dramatizar, pero aprendí que hay que ser menos cabezota y más astuto a la hora de elegir como se emplea el tiempo. Por eso, he terminado el resto de la wiki antes de empezar esta parte. Y por supuesto, he acotado bastante el tiempo disponible para ella.

### Pequeña recomendación (Incluye la imagen)
![Portada]()
Quiero recomendar la sexta canción del disco *Poesía Básica*, un proyecto musical lanzado en 2001 por una pintoresca agrupación conformada por integrantes de *Extremoduro* y *Platero y Tú*, junto con la colaboración de un poeta independiente conocido como *Manolo Chinato*. En ella , *Robe Iniesta* recita uno de los poemas de *Chinato*, acompañado por una pieza de rock sinfónico que enfatiza la emoción del texto. Creo que es interpretable, pero para mí el texto habla sobre el ciclo de la vida y la muerte. Muy recomendabel

## Sobre los lugares interesantes
Bueno, dejémonos de mierdas intensitas y vayamos al turrón. Para incluir la pista de audio, he realizado un proceso de compresión por medio de la herramienta *ffmpeg*


### Conversión a AAC
El formato AAC es ampliamente compatible con navegadores y reproductores web. Para convertir un archivo MP3 a AAC con FFmpeg, he usado el siguiente comando:

```bash
ffmpeg -i input.mp3 -c:a aac -b:a 128k output.aac
```

#### Parámetros utilizados:
- `-i input.mp3`: Define el archivo de entrada en formato MP3.
- `-c:a aac`: Especifica el códec de audio AAC para la salida.
- `-b:a 128k`: Establece la tasa de bits en 128 kbps (puede ajustarse según la necesidad).
- `output.aac`: Nombre del archivo de salida en formato AAC.



### Conversión a Opus
El códec Opus ofrece una mayor eficiencia de compresión sin sacrificar calidad, aunque su compatibilidad con navegadores es menor. Valía la pena comprobarlo, por lo que utilicé el siguiente comando

```bash
ffmpeg -i input.mp3 -c:a libopus -b:a 96k output.opus
```

#### Nuevos parámetros:
- `-c:a libopus`: Utiliza el códec Opus.
- `-b:a 96k`: Configura la tasa de bits en 96 kbps, buscando realizar .

### Comparación de Formatos
[AAC](https://github.com/yodak025/LTAW-Practicas/blob/main/P0/wiki/TresPuertas.aac)
[Opus](https://github.com/yodak025/LTAW-Practicas/blob/main/P0/wiki/TresPuertas.opus)
<audio controls>
  <source src="https://github.com/yodak025/LTAW-Practicas/blob/main/P0/wiki/TresPuertas.aac" type="audio/mpeg">
  Tu navegador no soporta el audio.
</audio>
<audio controls>
  <source src="https://github.com/yodak025/LTAW-Practicas/blob/main/P0/wiki/TresPuertas.opus" type="audio/mpeg">
  Tu navegador no soporta el audio.
</audio>

## Conclusión
Para garantizar compatibilidad con la mayoría de los navegadores y reproductores web, se recomienda utilizar **AAC en contenedor MP4**. Si el objetivo es máxima compresión con buena calidad y se acepta menor compatibilidad, **Opus** es una alternativa viable.

