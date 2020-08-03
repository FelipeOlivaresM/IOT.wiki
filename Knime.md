Para la instalación de este programa lo primero que se realiza es la descarga del ejecutable [click aquí](https://www.knime.com/downloads). Una vez descargado se procede a abrir una terminal para ingresar a la ruta donde quedo el archivo. A continuación un ejemplo de como hacer el ingreso a la carpeta desde la terminal.

```python
cd Descargas
```
Luego se descomprime el archivo descargado con la siguiente linea de código: $ 
```python
sudo tar -xvzf nombreArchivo.tgz
```
Cuando se termine este proceso se recomienda hacer el cambio del parámetro relacionado al consumo de memoria RAM del programa y adecuarlo a las características del equipo donde se vaya a emular. Para hacer este cambio se abre una nueva terminal y se hará ingreso a la carpeta descomprimida, la siguiente linea  de código muestra como sería el ingreso hasta este paso.
```python
cd Descargas/nombreCarpetaDescomprmida/knime.version
```
Finalmente con la ayuda de cualquier editor de texto se abre el archivo "knime.ini" y se cambia el parámetro -Xmx al valor deseado en gigabytes (GB). Cuando se complete esta configuración se procede a ejecutar el archivo "knime".