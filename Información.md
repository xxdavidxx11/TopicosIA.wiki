# Tópicos Inteligencia Artificial 

## Articulo
El articulo a desarrollar es titulado "Stock price prediction using LSTM, RNN and CNN", el cual utiliza las CNN para poder Predecir comportamientos de las divisas

[Link de Paper](https://www.researchgate.net/publication/321503983_Stock_price_prediction_using_LSTM_RNN_and_CNN-sliding_window_model)

## Integrantes
El grupo esta conformado por:
* David Rolando Neyra Gutiérrez

## Preprocesamiento
Una vez obtenido los datos, debemos separar los datos de Testing y los de Entrenamiento, luego ordenamos por el campo "Date" y nos situamos en el inicio

`df = df.sort_values(by=['Date'])`

`df.head()`

Luego Procesamos los datos High, Low y Mid Price de cada uno de los Batch

`high_prices = df.loc[:,'High'].as_matrix()`

`low_prices = df.loc[:,'Low'].as_matrix()`

`mid_prices = (high_prices+low_prices)/2.0`

Separamos la cantidad de Datos de Cada uno de ellos
`train_data = mid_prices[:11000]`

`test_data = mid_prices[11000:]`

`scaler = MinMaxScaler()`
`train_data = train_data.reshape(-1,1)`
`test_data = test_data.reshape(-1,1)`

Procedemos a transformar los datos que obtenemos
`smoothing_window_size = 2500`

`for di in range(0,10000,smoothing_window_size):`

`    scaler.fit(train_data[di:di+smoothing_window_size,:])`

`    train_data[di:di+smoothing_window_size,:] = scaler.transform(train_data[di:di+smoothing_window_size,:])`

`scaler.fit(train_data[di+smoothing_window_size:,:])`

`train_data[di+smoothing_window_size:,:] = scaler.transform(train_data[di+smoothing_window_size:,:])`

`train_data = train_data.reshape(-1)`

`test_data = scaler.transform(test_data).reshape(-1)`

Para poder gestionar todos los datos asi como procesarlos, se creo la Clase

`class DataGeneratorSeq(object)`

## Red Convusional Arquitectura
* train_X,train_Y = Variables de Entrenamiento
* test_X, test_Y = Variables de Testing de la información
* epoch = Numero de veces que se realizara el entrenamiento
* train_input = Variable de Entrada de Entrenamiento
* train_input = Variable de Salida de Entrenamiento
* bias = Bias de ingreso de los Datos
* tf.contrib.rnn.LSTMCell = Funcion RNN para LSTM del Paper
* tf.nn.dynamic_rnn = Entrenamiento de TensorFlow con la CNN
* tf.train.AdamOptimizer(learning_rate) = Optimatizacion de los datos de Entrada


## Base de Datos
La Base de Datos que se Utiliza son 2:
### Kaggle:
Disponible para todos, teniendo la cuenta de ingreso de Kaggle
[Link de Descarga](https://www.kaggle.com/borismarjanovic/price-volume-data-for-all-us-stocks-etfs) 245 Mb

### alphavantage:
Se obtiene los datos por medio de Internet, se debe tener una Key de Acceso
[Link de Key](https://www.alphavantage.co/support/#api-key) Tamaño depende de la Base de datos a descargar

`url_string = "https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol=%s&outputsize=full&apikey=%s"%(ticker,api_key)`

## Entrenamiento
Ejemplo de Entrada CNN

`tf.nn.dynamic_rnn(multi_cell, tf.expand_dims(ejemplo_entrada,0),initial_state=tuple(initial_sample_state), time_major = True, dtype=tf.float32)`

Ejemplo de Entrada RNN

`tf.contrib.rnn.LSTMCell(num_units=num_nodes[li],state_is_tuple=True,initializer= tf.contrib.layers.xavier_initializer())`

## Evaluación
Ejemplo de Entrada Evaluacion

`sample_prediction = tf.nn.xw_plus_b(tf.reshape(sample_outputs,[1,-1]), w, b)`

## Características de la Computadora

* Marca: Asus
* Serie: X541U
* CPU: Intel Core i5-6198DU, up to 2.8GHz
* Memoria: 4Gb
* Disco Duro: 500Gb
* Sistema Operativo: Ubuntu 16.04
* Tarjeta de Video: NVIDIA GEFORCE 920MX

## Imagenes

Resultados de prueba1.py

![Prueba1](https://github.com/xxdavidxx11/TopicosIA/blob/master/Imagenes/Resultado3.png)

Resultados de prueba2.py

![Prueba2](https://github.com/xxdavidxx11/TopicosIA/blob/master/Imagenes/Resultado2.png)

Resultados de prueba3.py

![Prueba3](https://github.com/xxdavidxx11/TopicosIA/blob/master/Imagenes/Resultado.png)