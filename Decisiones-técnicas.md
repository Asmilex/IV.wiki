En esta página discutiremos las decisiones técnicas tomadas a lo largo del desarrollo.

## Librerías de Python

WIP

- Poetry
- Taskipy
- Pytest
- Opencv
- toml 
- pycompile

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
