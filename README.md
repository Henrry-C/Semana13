# Sistema Básico de Gestión de Garaje 

## Descripción

Esta aplicación es un **sistema básico de gestión de garaje** desarrollado en **Python** utilizando **Tkinter** para la interfaz gráfica.

El sistema permite **registrar vehículos que ingresan a un garaje** y visualizar la información en una tabla dentro de la aplicación.

El proyecto fue desarrollado siguiendo una **arquitectura modular**, separando el código en **modelos, servicios, interfaz gráfica y archivo principal**, con el fin de mantener una estructura organizada y fácil de mantener.



## Funcionalidades

La aplicación permite:

* Registrar vehículos en el sistema.
* Ingresar información básica del vehículo:

  * Placa
  * Marca
  * Propietario
* Visualizar los vehículos registrados en una **tabla dentro de la interfaz gráfica**.
* Limpiar los campos del formulario.
* Manejar los eventos de botones para interactuar con el sistema.



## Tecnologías utilizadas

* **Python 3**
* **Tkinter** (interfaz gráfica)
* **Programación orientada a objetos (POO)**




### Descripción de cada módulo

**modelos/**

* Contiene las clases que representan los datos del sistema.
* `vehiculo.py` define la clase `Vehiculo`.

**servicios/**

* Contiene la lógica del programa.
* `garaje_servicio.py` permite agregar y obtener vehículos registrados.

**ui/**

* Contiene la interfaz gráfica desarrollada con Tkinter.
* `app_tkinter.py` gestiona los formularios, botones y la tabla de vehículos.

**main.py**

* Archivo principal que inicia la aplicación.



## Instalación y ejecución

### 1. Clonar o descargar el proyecto

Descargar la carpeta `garaje_app`.

### 2. Verificar Python

Asegurarse de tener **Python 3 instalado**.

Para verificar:


python --version


### 3. Ejecutar la aplicación

Abrir una terminal en la carpeta del proyecto y ejecutar:


python main.py


Esto abrirá la **ventana del sistema de gestión de garaje**.



## Uso del sistema

1. Ingresar los datos del vehículo:

   * Placa
   * Marca
   * Propietario

2. Presionar el botón **"Agregar Vehículo"**.

3. El vehículo aparecerá en la **tabla de vehículos registrados**.

4. Presionar **"Limpiar"** para borrar los campos del formulario.




