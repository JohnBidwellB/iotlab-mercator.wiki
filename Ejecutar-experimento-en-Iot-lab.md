Para ejecutar un nuevo experimento ir a [New experiment](https://www.iot-lab.info/testbed/experiment)

1. Experimento con nombre *test* y duración 10 minutos.

2. En nodos hay 3 opciones a escoger, donde para este experimento seleccionaremos nodos en el menú `host name / map`, filtraremos por sitio *grenoble*, arquitectura *m3* y mobility *not mobile*.

3. Seleccionar los nodos a utilizar en el mapa y añadirlos al experimento.

![selección de nodos](https://i.ibb.co/xhQY7FQ/Screen-Shot-2020-07-14-at-00-43-38.png)

4. Añadir el firmware (*tutorial_m3*) y perfil de monitorio a utilizar (*test*).

5. Ejecutar el experimento presionando **Submit experiment**

6. Una vez generado, el experimento se puede monitorear desde el dashboard, donde cada nodo tiene una serie de acciones posible a realizar. Dentro de estas acciones se puede abrir una terminal interactiva que permite monitorear la temperatura y consumo del nodo, enviar paquetes, parpadear el led, entre otras opciones.

### Monitoreo desde CLI

Es posible interactuar y monitorear los nodos desde la línea de comandos utilizando **netcat**. Para esto en la terminal `nc <devicehostname> 20000`, donde <devicehostname> corresponde al nodo a monitorear. Ejemplo `nc m3-118.grenoble.iot-lab.info 20000`.

![netcat](https://i.ibb.co/bzrKtbK/Screen-Shot-2020-07-14-at-02-10-23.png)

En caso de tener un experimento con varios nodos, el utilizar netcat resulta dificil debido a que se requiere utilizar una terminal por cada nodo a monitorear. Para resolver este problema existe el script **serial aggregator** que dentro de la CLI de IoT-LAB permite monitorear los nodos de una manera más sencilla.

Para utilizar serial aggregator se debe generar el script. Para esto, iniciar sesión vía SSH y crear el fichero `aggregator_script` con el siguiente contenido:

```bash
#!/bin/bash

# Redirect all nodes serial output to a file
readonly OUTFILE="${HOME}/.iot-lab/${EXP_ID}/aggregator_log"

echo "Launch serial_aggregator with exp_id==${EXP_ID}" >&2
serial_aggregator -i ${EXP_ID} 2> /dev/null 1> ${OUTFILE}
```

Serial aggregator funciona sobre el experimento que actualmente se está ejecutando, para esto, ejecutar un experimento y luego dentro de la CLI de IoT-LAB ejecutar el script.

![Serial aggregator](https://i.ibb.co/vkz5pkL/Screen-Shot-2020-07-14-at-02-05-31.png)