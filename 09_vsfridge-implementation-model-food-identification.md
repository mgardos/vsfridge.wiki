### Entrenamiento y validacion del modelo de identificacion de alimentos

#### Identificación de alimentos mediante Transfer Learning

Empleando una red neural convolucional previamente entrenada en el reconocimiento de objetos, y reentrenando toda o parte de las capas convolucionales y/o densas, es posible simplificar y agilizar la creación de un modelo capaz de identificar alimentos con alto grado de exactitud.

A continuación se presentan las pruebas realizadas empleando diversas arquitecturas de CNN y conjuntos de datos con imagenes de alimentos, que permiten decidir sobre el modelo de identificación de alimentos a emplear. Dichas pruebas están implementadas en lenguaje Python, empleando librerias como TensorFlow, Keras, Numpy y Scikit-learn.

#### Identificación de alimentos mediante arquitectura VGG16 sobre conjunto de datos Food-11

https://github.com/mgardos/food-recon-dl/blob/master/food_class_vgg16_retrain_dense.ipynb