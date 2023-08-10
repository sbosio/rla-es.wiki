
Para generar el diccionario corrector para Vim/Neovim 7.x o superior debes ejecutar la instrucción

```./make_dict.sh --localizacion=es_ES```

La localización ```es_ES``` indica que se va a generar el diccionario en español para España. Si deseas generar el diccionario para otra región, debes especificar la localización correspondiente. Por ejemplo, para generar el diccionario para Argentina, la localización es ```es_AR```.

Una vez finalizada la ejecución del script se habrá creado el archivo ```es_ES.oxt```. Debes descomprimir este archivo (puedes usar el programa unzip) y crea el archivo de diccionario para Vim ejecutando ```:mkspell es es_ES``` dentro de Vim, debes estar en el mismo directorio donde se extrajo el archivo ```es_ES.oxt```.

Finalmente, mueve el archivo ```es.utf-8.spl``` generado al directorio ```$HOME/.vim/spell``` o al directorio ```spell``` de Vim. En mi ordenador está en ```/usr/share/vim/vim74/spell```, pero la ruta puede variar dependiendo del sistema operativo.

Para comprobar que se ha instalado correctamente, abre Vim de nuevo y ejecuta ```:set spell spelllang=es```. A continuación, escribe algún texto en español con alguna palabra mal escrita. Las palabras mal escritas deben aparecer
resaltadas.

Para encontrar más información sobre la corrección ortográfica, ejecuta ```:h spell``` dentro de Vim.

En el artículo [Corrector ortográfico en Vim](http://www.freakspot.net/corrector-ortografico-en-vim/) de Freak Spot puedes encontrar una guía de instalación acompañada de un vídeo mostrando el proceso.