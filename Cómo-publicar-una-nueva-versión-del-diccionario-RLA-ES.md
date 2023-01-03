# Introducción #

La mayoría de este proceso sólo puede seguirse por miembros del proyecto con los permisos suficientes y cuentas en los sitios de extensiones de LibreOffice, OpenOffice y Mozilla. Por favor, para evitar duplicidades en esos sitios, no intentes llevar a cabo estos pasos por tu cuenta sin antes contactar con miembros de este proyecto y obtener respuesta nuestra en un plazo razonable.

# Lista de pasos previos para publicar una versión del diccionario RLA-ES #

* Se parte de una situación del diccionario en `ortografia/palabras` que se considera apta para publicar una nueva versión del diccionario, con todos los cambios subidos al repositorio oficial.
* Descargar la última lista de sinónimos en http://openthes-es.berlios.de/ (este paso y los dos siguientes están en suspenso porque el sitio web citado ha desaparecido).
* Situar los archivos en `sinonimos/palabras` (o `sinonimos`, si no existe el directorio `palabras`).
* Ejecutar el script PHP `sinonimos/herramientas/checkThesaurus.php` en el directorio donde están los archivos de sinónimos recién descargados y extraídos. Este proceso elimina algunas inconsistencias de los archivos generados en la página oficial.
* Actualizar el número de versión y la fecha de descarga del fichero de sinónimos en el ficheros de configuración `.versiones.cfg`, lo cual se puede hacer con la orden `herramientas/make_dict.sh -c', ejecutada desde el sitio raíz del repositorio. En caso de que en algún momento fuese necesario modificar la estructura del archivo description.xml, hay información técnica disponible en el [sitio de OpenOffice.org](https://wiki.openoffice.org/wiki/Documentation/DevGuide/Extensions/description.xml). Por el momento, no hay documentación específica correspondiente al proyecto LibreOffice.
* Actualizar el fichero `Changelog.txt` en la misma carpeta con los cambios producidos más relevantes y subir los cambios al repositorio oficial.
* Una vez se esté seguro de que el repositorio está en el estado correcto para publicar la versión, hay que etiquetarla. La orden es `git tag -a vM.n.p`, donde `M` es el número de versión mayor y `n` el número de versión menor, siendo `p` un número de parcheo opcional (hasta ahora no lo hemos usado). Puede ejecutarse en este momento, o realizar antes el siguiente paso (generar uno o varios OXT) para probar los complementos. No olvidar subir los cambios al repositorio master, para lo cual hace falta una orden especial, ya que por defecto git push no sube las etiquetas: hay que escribir `git push origin <nombre_etiqueta>` (p.e.: `git push origin v2.0`).
* Generar los OXT (OpenOffice.org versión 3) y los XPI (Mozilla Firefox y Thunderbird) de todas las variantes de idioma usando `ortograf/herramientas/make_dict.sh -t`.
* En la vista __Code__ del proyecto en GitHub, hacer clic en __<n> releases__, en el panel derecho.
* Pulsar el botón __Draft a new release__.
* Si el repositorio en GitHub está actualizado con los últimos cambios, al comenzar a escribir el número de versión, debería aparecer la etiqueta que se ha añadido en el repositorio. Se elige o escribe.
* Rellenar un título del tipo "Versión vM.n.p" y un texto con los últimos cambios.
* En la parte inferior se pueden subir todos los archivos OXT y XPI. Es posible subir los archivos en varias tandas sucesivas.
* Marcar la casilla __This is a pre-release__ para permitir a otros miembros del proyecto probar los OXT/XPI antes de su publicación definitiva.
* Guardar cambios.
* Una vez probados los OXT/XPI, se puede editar la _release_ para desmarcar la casilla __This is a pre-release__ y guardar los cambios.

# Pasos para subir la extensión a OpenOffice.org #

* Subir los OXT al [catálogo de extensiones de OpenOffice.org](https://extensions.openoffice.org/en/search?f%5B0%5D=field_project_tags%3A157). Las distintas variantes regionales (y también la general) deben tener su propia extensión en el catálogo. Si no existe aún (faltan bastantes), crea un _issue_ aquí para pedirlo e indica si estarías dispuesto a encargarte a largo plazo de subir las nuevas versiones.
* Escribir a la [lista L10n de OpenOffice.org](http://openoffice.apache.org/mailing-lists.html#localization-mailing-list-public) anunciando la disponibilidad de los archivos en el catálogo de OpenOffice.org (no aceptan servidores de archivos externos).

# Pasos para subir la extensión a LibreOffice #

* Subir los OXT al [catálogo de extensiones de LibreOffice](http://extensions.libreoffice.org/extension-center/spanish-dictionaries). El proceso es relativamente largo y puede llevar perfectamente media hora o más, debido a la cantidad de metadatos que hay que cumplimentar, aunque se ha reducido bastante al subirse únicamente la variante es_ANY (antes se subían todas las variantes, pero ahora no se podría pasar de 4 o 5). Se puede establecer un estado de publicación que permite dejar la nueva versión en estado borrador, alfa, beta o candidata final hasta que esté todo completo y correcto.
* [Preparar un parche en Gerrit](https://wiki.documentfoundation.org/Development/gerrit) con la versión es_ANY.oxt.
  * La URL, para poder clonar el repositorio de diccionarios, es `git clone ssh://GerritUser@gerrit.libreoffice.org:29418/dictionaries`, donde GerritUser es un usuario que nos habremos creado en [gerrit](https://gerrit.libreoffice.org/). Hay que añadir un Git Hook para que se genere un changeset-id automáticamente, lo cual se hace situándose dentro del directorio del repositorio (`dictionaries`) y escribiendo `gitdir=$(git rev-parse --git-dir); scp -p -P 29418 GerritUser@gerrit.libreoffice.org:hooks/commit-msg ${gitdir}/hooks/` (ojo a la sustitución de GerritUser). Si el repositorio ya estaba clonado de veces anteriores, las órdenes serían `git pull` seguido de `git rebase -i` y, si es necesario (lo dirá el resultado de la orden anterior), `git rebase --continue`.
  * Luego se modifican o sustituyen los archivos con los de es_ANY.oxt. En concreto:
    * El archivo description.xml se actualiza manualmente con el número de versión (hay demasiadas diferencias entre la versión del repositorio de LibreOffice y la del OXT).
    * El archivo dictionaries.xcu no requiere actualización.
    * El archivo package_description.txt se actualiza manualmente con el número de versión.
    * El archivo README_es_ANY.txt del repositorio se sustituye con README.txt del OXT.
    * El archivo README_hyph_es_ANY.txt del repositorio se sustituye con el archivo del mismo nombre del OXT.
    * El archivo README_th_es_ANY.txt del repositorio se sustituye con README_th_es_ES.txt del OXT.
    * El archivo th_es_ANY_v2.dat del repositorio se sustituye con th_es_ES_v2.dat del OXT (y el archivo .idx del OXT se ignora porque es generado desde el propio repositorio durante el proceso de construcción del instalador de LibreOffice).
  * Por último, hay que hacer `git commit -a`, escribir un mensaje del tipo _Bring shipped Spanish dictionary up to version X.x_, y hacer el push con `git push origin HEAD:refs/for/master`.
* Escribir en la [lista de localización de LibreOffice.org](https://wiki.documentfoundation.org/Development/Dictionaries "updating dictionaries") anunciando la disponibilidad del parche (en inglés y con CC a Andreas Timar). En la versión 0.8, hemos recibido la ayuda de Jacobo Aragunde para [preparar el parche](https://gerrit.libreoffice.org/#/c/15285/).

# Pasos para subir la extensión a Mozilla Add-ons #

Actualmente, sabemos con seguridad que se están generando a partir del proyecto RLA-ES los XPI de las versiones [es-AR](https://addons.mozilla.org/ES/firefox/addon/diccionario-espa%C3%B1ol-argentina/), [es-CL](https://addons.mozilla.org/ES/firefox/addon/diccionario-de-espa%C3%B1ol-chile/), [es-ES](https://addons.mozilla.org/es/firefox/addon/spanish-spain-dictionary/) y [es-MX](https://addons.mozilla.org/ES/firefox/addon/spanish-mexico-dictionary/). Dado que ahora los XPI se generan también directamente con el script make_dict.sh, basta con conectarse al listado de envíos de [Mozilla Add-ons](https://addons.mozilla.org/es/developers/addons) para añadir la nueva versión (obviamente, teniendo una cuenta con permisos validos para actualizar el complemento).

# Pasos para actualizar distros Linux:

## Fedora / CentOS / RHEL

- Para subir actualizaciones a esta familia de distribuciones Linux debemos acudir a la comunidad [Fedora](https://fedoraproject.org/). Las nuevas versiones de RHEL se alimentan de los trabajos en Fedora. Las versiones de CentOS son recompilaciones comunitarias de RHEL sin modificaciones mayores más allá de retirar marcas y referencias de producto de Red Hat. Las actualizaciones en Fedora pueden ser inmediatas, pero la propagación de las actualizaciones a RHEL/CentOS puede demorar muchísimo tiempo.

- RLA-ES es manejado en los siguientes repositorios:
  - https://src.fedoraproject.org/rpms/hunspell-es/ 
  - https://src.fedoraproject.org/rpms/hyphen-es
  - https://src.fedoraproject.org/rpms/mythes-es

- Para cada cual, y para cada nueva versión, debe realizarse un fork + pull-request al estilo de https://src.fedoraproject.org/rpms/hunspell-es/pull-request/1
- parece obvio que si en una nueva versión del corrector no hay cambios en los contenidos de hyphen-es o mythes-es no sería preciso actualizar estos respectivos paquetes
- en teoría todo el proceso de creación de forks+PR estaría accesible a cualquier usuario dispuesto a [crear una cuenta Fedora (FAS)](https://admin.fedoraproject.org/accounts/).

Contacto: @olea

## Debian

- (Por hacer)

## OpenSUSE

- (Por hacer)
