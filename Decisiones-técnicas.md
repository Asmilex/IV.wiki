En esta página discutiremos las decisiones técnicas tomadas a lo largo del desarrollo.

## Librerías de Python

- Se ha escogido [Poetry](https://python-poetry.org/). Es un gestor muy sencillo, que funciona bien y es fácil de usar. Además, es de los más recomendados por la comunidad. Presenta varios puntos fuertes que lo ponen por encima de Invoke: 
  1. Facilidad para configurarlo: el uso de ficheros TOML simplifica la configuración necesaria.
  2. Se le pueden acoplar extensiones para complementar el ecosistema. 
- [Taskipy](https://github.com/illBeRoy/taskipy) es una de las extensiones mencionadas anteriormente. Es el task runner que hemos elegido. Su mayor punto fuerte es la facilidad de instalación y creación de tareas. La integración con Poetry es su mayor punto fuerte.
- Como framework de testeo se ha escogido [Pytest](https://docs.pytest.org/en/6.2.x/). La decisión ha sido sencilla: es el framework adoptado por la comunidad. Funciona de forma muy sólida y su uso extendido permite encontrar fácilmente documentación.
- Para el preprocesamiento de imágenes se utiliza [OpenCV](https://opencv.org/). Tras considerar otras librerías de ML y visión por computador, finalmente se eligió esta. Se utiliza para la extracción de características.
- Dado que Poetry usa **toml** por detrás, necesitamos instalar esta dependencia. Por tanto, aprovecharemos para almacenar la configuración de Vin en toml. En general, este tipo de archivos presentan un buen punto medio en la escala de complejidad, siendo JSON uno de los más sencillos y YAML uno de los más potentes. Podríamos haber considerado YAML, pero debido a Poetry, no merece la pena añadir otra dependencia más.

## Docker

Hemos generado un contenedor de Docker para realizar el testeo de las fuentes en diferentes versiones de Python. Se encuentra en [asmilex/iv en Dockerhub](https://hub.docker.com/r/asmilex/iv).

Como contenedor base se ha escogido el [oficial de Python](https://hub.docker.com/_/python). Se probaron las versiones de alpine, pero los tiempos de compilación de las dependencias aumentaron significativamente. Hay más información en [esta](https://pythonspeed.com/articles/alpine-docker-python/) entrada.

También se investigaron otras opciones, pero la más sólida es la oficial. El problema de este programa reside en la compilación de los fuentes. Ningún contenedor que pude encontrar traía las dependencias necesarias. 

Como muestra este blog, hay motivos sólidos para escoger la [imagen base](https://pythonspeed.com/articles/base-image-python-docker-images/).

## Integración continua 

WIP

Desarrollo en #27.

- CircleCI (por qué: configuración, gratuito, integración con Github).
  - Linting con black (por qué Black y no pylint, flake8 u otros).
  - Testeo con contenedores diferentes versiones del contenedor asmilex/iv, matrices, versiones de Python.
- Actions
- Problemas de Travis. 
