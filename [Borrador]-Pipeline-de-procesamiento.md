Para solventar el problema del etiquetado de imágenes, se quiere implementar una pipeline de procesamiento. A continuación, se introducirá un concepto de cómo debería ser ésta (fecha de escritura: 30/09/2021).

Las etiquetas [Mx] corresponden a la fase del desarrollo. Ve al [roadmap](https://github.com/Asmilex/IV/wiki/Roadmap) para conocer más detalles
## Lógica principal

1. **Preprocesado**.
   1. Input de imágenes
      1. Una sola imagen [M1]
      2. Varias imágenes [M2]
      3. Directorio con imágenes [M2]
   2. Downscaling a una resolución baja
   3. Obtención de características principales de la foto: aplicar diferentes tipos de transformadas para conseguir un vector. (Este paso y el anterior son intercambiables. Se determinará durante el desarrollo).
2. [**Workflow de entrenamiento**](#entrenamiento-de-la-red) de la red (Determinar durante el desarrollo si es más favorable implementarlo de forma paralela o cada cierto tiempo)
3. **Aproximación**.
   1. En principio, se va a usar K Nearest Neighbours. Es un algoritmo sencillo de implementar y que podría dar buenos resultados.
4. **Etiquetado**.
   1. Si el resultado es incorrecto, el usuario debe introducir la etiqueta que debería llevar. Estudiar si se deberían fijar las categorías de antemano.
5. **Postprocesado** [M3].
   1. Aplicar diferentes técnicas, como waifu2x.

## Entrenamiento de la red

Se estudiará cuándo es el momento idóneo para entrenar a la red. No se puede hacer sobre la marcha, conforme los usuarios introducen imágenes. Siempre debe existir un modelo funcional. Cada cierto tiempo, el modelo se reemplaza usando la nueva información que se obtiene de los inputs de los usuarios.