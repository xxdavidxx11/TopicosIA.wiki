# Tópicos Inteligencia Artificial 

##Articulo
El articulo a desarrollar es titulado "Stock price prediction using LSTM, RNN and CNN", el cual utiliza las CNN para poder Predecir comportamientos de las divisas

[Link de Paper](https://www.researchgate.net/publication/321503983_Stock_price_prediction_using_LSTM_RNN_and_CNN-sliding_window_model)

##Integrantes
El grupo esta conformado por:
* David Rolando Neyra Gutiérrez

##Preprocesamiento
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

##Red Convusional Arquitectura

##Base de Datos

##Entrenamiento

##Evaluacion

## Características de la Computadora

* Marca: Asus
* Serie: X541U
* CPU: Intel Core i5-6198DU, up to 2.8GHz
* Memoria: 4Gb
* Disco Duro: 500Gb
* Sistema Operativo: Windows
* Tarjeta de Video: NVIDIA GEFORCE 920MX

