Welcome to the deploy-models wiki!

# Introducción

El código está disponible aqui. A continuación vamos a explorar acerca cómo desplegar fácilmente tus modelos en sklearn como un endpoint de API usando el framework fastAPI. Se recomienda estar familiarizado con sklearn y lo básico de APIs. 

## Antes de iniciar:

Aquí hay algunos recursos que pueden ayudarte a familiarizarte:


* Documentación de fastAPI [link](https://fastapi.tiangolo.com/)
* Introducción a APIs [link](https://www.freecodecamp.org/news/what-is-an-api-in-english-please-b880a3214a82/)

Ahora sí, para iniciar vamos a ejecutar los siguientes comandos.

`git clone https://github.com/deiry/deploy-models`

`cd deploy_models`

# Estructura del proyecto

En este tutorial se explicarán como desplegar un modelo de la forma sencilla y simple, sin embargo, si desean realizar una estructura más completa para un sistema más robusto pueden entrar aquí [link](https://github.com/eightBEC/fastapi-ml-skeleton/tree/master/fastapi_skeleton)

En este proyecto vamos a crear dos carpetas de la siguiente forma:

> model
> >  model_building.ipynb
>
> > model_neigh.joblib

> api
> > main.py

> Dockerfile


* `model/model_building.ipynb` -  Donde vamos a entrenar y guardar el modelo en un archivo con extensión 'joblib' 
* `model/api_testing.ipynb` - Donde vamos a probar la API, una vez se despliegue el modelo.
* `model/model_1.joblib` - Modelo guardado.
* `app/main.py` - ¡Aquí está la magia de la API!
* `Dockerfile` - Instancia de docker


# Construir el modelo

Se puede usar cualquier notebook que está disponible en el repositorio del curso [link](https://github.com/jdariasl/ML_IntroductoryCourse/tree/master/Labs), en este caso vamos a usar un ejemplo sencillo para mejor ilustración, se va a entrenar un K vecinos más cercano con el dataset iris, esto se hará en el archivo `model_building.ipynb`

Estas son las librerías que usaremos:

`from sklearn import datasets`

`from sklearn.neighbors import KNeighborsClassifier`

`import matplotlib.pyplot as plt`

`import numpy as np`


Ahora separamos el conjunto de entrenamiento y test, esto es con el fin de probar la API con esta última partición. El 70% es para entrenamiento y el resto para test.

`(X, y) = datasets.load_iris(return_X_y=True)`

`N = np.size(X,0)`

`split = int(N*0.7)`

`X_train, y_train = X[0: split], y[0: split]`

`X_test, y_test = X[split:N], y[split:N]`

A continuación, vamos a entrenar el modelo con 3 vecinos:

`neigh = KNeighborsClassifier(n_neighbors=3)`
`neigh.fit(X_train, y_train)`

Y una vez entrenado usaremos la librería joblib para guardar el modelo:

`from joblib import dump, load`
`dump(neigh, 'model_neigh.joblib')`

Ahora bien, ya tenemos entrenado y guardado el modelo ya podemos construir el endpoint.

# Contruyendo la API

Vamos a crear la API, dentro de la carpeta `/api` usaremos el archivo `main.py``
