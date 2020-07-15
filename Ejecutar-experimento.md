Tras haber preparado todo el entorno para ejecutar mercator:

1. Conectarse vía SSH

```
ssh <username>@grenoble.iot-lab.info
```

2. Navegar a la carpeta app, que contiene el script a ejecutar.

```
cd mercator/code/software/app
```

3. Ejecutar el script:

```python
python mercatorRunExperiment.py grenoble <firmware_name>
```

<firmware_name> hace referencia al firmware a utilizar en cada nodo del experimento. Estos firmwares se encuentran en la carpeta *code/firmware* de mercator. El repositorio ya cuenta con un firmware para nodos m3, por lo que el comando a ejecutar sería:

```python
python mercatorRunExperiment.py grenoble iotlab-m3.elf
```

## Parámetros del script

El script posee una serie de parámetros que se pueden configurar para cada experimento:

* -d: Permite cambiar la duración del experimento en minutos. _Default 10_
* -n: Número de nodos a utilizar. _Default all_
* -p: Número de paquetes por transacción. _Default 100_
* -t: Número de transacción. _Default 1_
* -s: Tamaño de cada paquete en bytes. _Default 10_