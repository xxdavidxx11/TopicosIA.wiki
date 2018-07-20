# Tópicos Inteligencia Artificial 

## Características de la Computadora

* Marca: Asus
* Serie: X541U
* CPU: Intel Core i5-6198DU, up to 2.8GHz
* Memoria: 4Gb
* Disco Duro: 500Gb
* Sistema Operativo: Windows
* Tarjeta de Video: NVIDIA GEFORCE 920MX

## Pre requisitos 

1. Descargar Visual Studio 2013 Ultimate update 5 [Link de Descarga](https://go.microsoft.com/fwlink/?LinkId=532506&clcid=0x409)
2. Descargar Starcraft Brood War versión 1.16.1 [Link de Descarga](http://files.theabyss.ru/sc/starcraft.zip)
3. Descargar BWAPI 4.1.2 [Link de Descarga](https://github.com/bwapi/bwapi/releases/download/v4.1.2/BWAPI_412_Setup.exe)
4. Descargar BWTA 2.2 [Link de Descarga](https://bitbucket.org/auriarte/bwta2/downloads/BWTAlib_2.2.7z)

## Pasos para la Instalación 

1. Instalar Visual Studio 2013 Ultimate update 5
2. Instalar Starcraft 1.16.1
  * Descomprimir el archivo starcraft.zip donde desee.
  * Ejecutar como administrador el archivo SETUP:EXE
  * Abrir la aplicación para ver que este instalado correctamente 
3. Instalar BWAPI
  * Instalar BWAPI_412_Setup.exe como Administrador (Ejem: c:librerias\)
  * Tener en cuenta que reconoce la version de Starcraft Predeterminada
  * Seguir los pasos de instalacion
4. Instalar BWTA
  * Descomprimir el archivo BWTAlib_2.2.7z (Ejem: c:librerias\)
  * Se genera 3 carpetas (include,lib y windows)
  * Abrimos la carpeta windows y encontraremos dos archivos .dll, los copiamos en c:windows

## Pasos de Configuracion
1. Configurar BWAPI
* Ingresamos a variables de Entorno
* Creamos la Variable BWAPI_DIR en la direccion colocamos donde instalamos BWAPI

2. Configurar BWTA

* Ingresamos a variables de Entorno
* Creamos la Variable BWAPI_DIR en la direccion colocamos donde instalamos BWAPI

![Variable de Entorno](https://github.com/davechurchill/ualbertabot/wiki/images/environment.jpg)

## Pasos para compilación git
1. Descargamos el git de [Ualbertabot](https://github.com/davechurchill/ualbertabot) 
2. Ingresamos a ualbertabot-master\UAlbertaBot\VisualStudio
3. Abrimos UAIbertaBot.sln con Visual Studio
4. Cambiar la forma de compilación a Release
5. En la barra de menús ingresamos a Build --> Build Solution o (Ctrl+Shift+B)
6. Generara el archivo ualbertabot-master\UAlbertaBot\bin\UAIbertaBot.dll

## Pasos para compilar ExampleAIModule
1. Ingresamos a la carpeta donde Instalamos BWAPI 
2. Abrimos BWAPI\ExampleAIModule\ExampleAIModule.vcxproj con Visual Studio
3. Cambiar la forma de compilación a Release
4. En la barra de menús ingresamos a Build --> Build Solution o (Ctrl+Shift+B)
5. Generara el archivo BWAPI\Release\ExampleAIModule.dll

## Pasos para configurar StarCraft
1. Ingresamos donde instalamos StarCraft 1.16.1
2. Ingresamos a la carpeta bwapi-data
3. Creamos la carpeta AI
4. Copiamos dentro de la Carpeta AI el archivo ExampleAIModule.dll
5. Copiamos dentro de la Carpeta AI el archivo UAIbertaBot_Config.txt el cual encontramos en ualbertabot-master\UAlbertaBot

## Correr el Proyecto 
1. Vamos a BWAPI\Chaoslauncher
2. Ejecutamos como administrador Chaoslauncher.exe
3. Seleccionamos BWAPI 4.1.2 Injector [RELEASE]
4. Hacemos click en el boton Config
5. En el archivo que se abrirá modificamos la variable ai
ai = (Ruta)\BWAPI\ualbertabot-master\UAlbertaBot\bin\UAlbertaBot.dll
ai_dbg = bwapi-data/AI/ExampleAIModuled.dll
6. Hacemos click en el boton Start

![Chaoslauncher](https://github.com/xxdavidxx11/BWAPI/blob/master/imagenes/Chaoslauncher.png)

7. Se abrira el Starcraft y Singler Player --> Expansion --> Creamos nombre --> Custom Game --> Seleccionamos un mapa --> Aceptamos
8. Starcraft correrá con el bot que creamos

![Chaoslauncher](https://github.com/xxdavidxx11/BWAPI/blob/master/imagenes/Chaoslauncher.png)

## Puesta en Marcha

![Chaoslauncher](https://github.com/xxdavidxx11/BWAPI/blob/master/imagenes/sc1.png)

![Chaoslauncher](https://github.com/xxdavidxx11/BWAPI/blob/master/imagenes/sc2.png)
