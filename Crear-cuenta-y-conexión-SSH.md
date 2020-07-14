IoT-LAB proporciona una instalación adecuada para probar redes utilizando dispositivos con pequeños sensores inalámbricos y objetos de comunicación heterogéneos.

IoT-LAB proporciona Testbed, que es una plataforma abierta que permite saber qué es lo que está pasando en los experimentos monitoreando el consumo de energía o la señal de radio de cada dispositivo. Analyze network protocol with packet sniffer tools.

## Creación de cuenta y configuración de entorno

Ingresar a https://www.iot-lab.info/testbed/signup y crear una cuenta.

Navegar a My resources, dentro se podrán configurar distintos perfiles de monitoreo y firmwares para los dispositivos.

1. Crear un perfil de monitoreo llamado "test", con arquitectura **m3** y que monitoree el consumo y radio, como muestra la siguiente captura.

![Monitor](https://i.ibb.co/FVJrj9q/Screen-Shot-2020-07-14-at-00-06-18.png)

2. Añadir un nuevo firmware, para esto descargar el firmware **iotlab_m3_tutorial** que se encuentra en la sección de presets.

![Firmware](https://i.ibb.co/F4DgrmN/Screen-Shot-2020-07-14-at-00-13-12.png)

### SSH key

Navegar a la [configuración](https://www.iot-lab.info/testbed/account) de la cuenta para añadir una llave SSH.

1. Seguir el [siguiente tutorial](https://www.iot-lab.info/docs/getting-started/ssh-access/) para asociar la llave SSH de su computadora a su cuenta en IoT-LAB.

2. Iniciar sesión, para esto en la terminal ejecutar `ssh <username>@grenoble.iot-lab.info`, donde <username> corresponde al nombre de usuario registros en su cuenta, luego pedirá la contraseña de acceso.

2.1 También es posible iniciar sesión utilizando como salida gráfica el propio computador utilizando la etiqueta -X al iniciar sesión vía SSH. `ssh -X <username>@grenoble.iot-lab.info`. En MacOS es necesario tener instalado [xquartz](https://www.xquartz.org/).
