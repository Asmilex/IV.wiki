En esta página discutiremos las decisiones técnicas tomadas a lo largo del desarrollo.

## Librerías de Python

- Se ha escogido [Poetry](https://python-poetry.org/). Es un gestor muy sencillo, que funciona bien y es fácil de usar. Además, es de los más recomendados por la comunidad. Presenta varios puntos fuertes que lo ponen por encima de Invoke: 
  1. Facilidad para configurarlo: el uso de ficheros TOML simplifica la configuración necesaria.
  2. Se le pueden acoplar extensiones para complementar el ecosistema. 
- [Taskipy](https://github.com/illBeRoy/taskipy) es una de las extensiones mencionadas anteriormente. Es el task runner que hemos elegido. Su mayor punto fuerte es la facilidad de instalación y creación de tareas. La integración con Poetry es su mayor punto fuerte.
- Como framework de testeo se ha escogido [Pytest](https://docs.pytest.org/en/6.2.x/). La decisión ha sido sencilla: es el framework adoptado por la comunidad. Funciona de forma muy sólida y su uso extendido permite encontrar fácilmente documentación.
- Para el preprocesamiento de imágenes se utiliza [OpenCV](https://opencv.org/). Tras considerar otras librerías de ML y visión por computador, finalmente se eligió esta. Se utiliza para la extracción de características.
- Dado que Poetry usa toml por debajo, necesitamos instalar de todas formas esta dependencia. Por tanto, aprovecharemos para almacenar la configuración de Vin en este formato. En general, este tipo de archivos presentan un buen punto medio en la escala de complejidad, siendo JSON uno de los más sencillos y YAML uno de los más potentes. Podríamos haber considerado YAML, pero debido al anterior motivo, no merece la pena añadir otra dependencia más. No necesitamos cargar estructuras complejas, así que prescindimos directamente de YAML. Para la configuración del entorno se utiliza el archivo .env. La clase de configuración se encargará de cargarlas automáticamente si detecta un archivo válido.
- Para el logging usaremos loguru. Aunque al principio se usó la biblioteca logging de python, loguru aporta un par de ventajas. En primer lugar, configurarlo es mucho más sencillo. Es un logger pensado para la simpleza. Además, permite recoger errores con un simple decoradores, que no alteran la capa de abstracción (principio open - closed). Por último, ofrece salida coloreada a terminal. Aunque es únicamente un detalle visual, ayuda a identificar errores.



## Docker

Hemos generado un contenedor de Docker para realizar el testeo de las fuentes en diferentes versiones de Python. Se encuentra en [asmilex/iv en Dockerhub](https://hub.docker.com/r/asmilex/iv).

Como contenedor base se ha escogido el [oficial de Python](https://hub.docker.com/_/python). Se probaron las versiones de alpine, pero los tiempos de compilación de las dependencias aumentaron significativamente. Hay más información en [esta](https://pythonspeed.com/articles/alpine-docker-python/) entrada.

También se investigaron otras opciones, pero la más sólida es la oficial. El problema de este programa reside en la compilación de los fuentes. Ningún contenedor que pude encontrar traía las dependencias necesarias. 

Como muestra este blog, hay motivos sólidos para escoger la [imagen base](https://pythonspeed.com/articles/base-image-python-docker-images/).

## Integración continua 

Se han explorado diversos sistemas de integración continua. Principalmente, Travis, Actions y CircleCI. 
- Travis fue el principal sistema por el que se optó al principio. Sin embargo, presentó numerosos problemas. Entre ellos, la necesidad de usar tarjeta de crédito para iniciar el sistema, el [leak de claves](https://arstechnica.com/information-technology/2021/09/travis-ci-flaw-exposed-secrets-for-thousands-of-open-source-projects/) que tuvieron hace unos meses y su nefasto control de daños. Aunque es una opción muy sólida, y la asignatura estaba pensada para usarlo, al final optamos por los otros dos. 
- CircleCI funciona de manera similar a Travis. Aunque hay que habilitar el [checks API](https://docs.github.com/en/rest/reference/checks) y el setup fue un poco tedioso, el resto de la experiencia fue muy satisfactoria. La configuración inicial fue sencilla y su template estuvo bien documentada. Se ha utilizado para proveer los siguientes servicios: 
  - Linting mediante [black](https://pypi.org/project/black/). Se ha escogido black por las similitudes con mi estilo de programación personal. Hay muchos otros linters disponibles, como flake8 y pylint, siendo igual de buenos que black. 
  - Testeo con contenedores diferentes versiones del contenedor asmilex/iv mediante matrices. Las dependencias del programa fuerzan a que la versión de Python esté comprendida entre la 3.8 y la 3.10, así que probarlas todas fue lo más intuitivo. 
- Las Github Actions se han usado para construir los contenedores correspondientes de cada versión y subirlos a Dockerhub. Las Actions de la comunidad son muy cómodas, y resultó muy sencillo implementar este sistema. Se consideró usar Tox para evitar este CI, pero eso supondría añadir más dependencias innecesarias al sistema, por lo que se optó por este método.
