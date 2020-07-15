Los resultados obtenidos en cada experimento (tanto ejecutados en IoT-LAB como los ejecutados utilizando el script de mercator) se pueden encontrar en el directorio `~/.iot-lab/<experiment_id>`.  Dentro de cada experimento hay sub-carpetas que contienen la data recopilada por el monitor.

Para analizar esta data hay diferentes opciones:

1. Vía SSH en IoT-LAB:

* Conectarse por SSH utilizando el computador personal como salida gráfica:

```bash
ssh -X <username>@grenoble.iot-lab.info
```

Se puede graficar la data recopilada utilizando las herramientas **OML Plot Tools** que proporciona IoT-LAB.

* Para graficar el consumo energético del nodo.

```bash
plot_oml_consum -i ~/.iot-lab/<experiment_id>/consumption/<node>.oml
```

![Gráficos IoT-LAB](https://i.ibb.co/YySDNDy/Screen-Shot-2020-07-15-at-15-18-20.png)

* Para graficar la intensidad de la señal de radio emitida por el nodo.

```bash
plot_oml_radio -i ~/.iot-lab/<experiment_id>/radio/<node>.oml
```

2. De manera local.

Para poder visualizar los datos de manera local:

* Clonar repositorio de [OML Plot Tools](https://github.com/iot-lab/oml-plot-tools):

```git
git clone https://github.com/iot-lab/oml-plot-tools.git
```

* Copiar vía scp (u otro método) los resultados del experimento desde IoT-LAB a una carpeta local.

```
scp -r <username>@grenoble.iot-lab.info:~/.iot-lab/<experiment_id> <local_folder>
```

Luego, dentro de la carpeta de OML Plot Tools:

* Para graficar el consumo energético del nodo.

```bash
python plot_oml_consum -i <local_experiment_folder>/consumption/<node>.oml
```

* Para graficar la intensidad de la señal de radio emitida por el nodo.

```bash
python plot_oml_radio -i <local_experiment_folder>/radio/<node>.oml
```