Los siguientes pasos son necesarios para poder ejecutar en IoT-LAB experimentos basados en mercator.

## Prerrequisitos y preparación

1. Estar correctamente autentica en Iot-LAB, para esto, luego de entrar vía SSH, ejecutar:

```
iotlab-auth --user <username>
```

2. Tener configurada llave pública SSH para poder conectarse al servidor.

3. Crear un perfil de monitoreo con nombre **mercator**, arquitectura de nodos **m3** y el resto de opciones opcionales.

4. Estar conectado vía SSH a IoT-LAB en el servidor **grenoble** preferentemente y clonar el repositorio [Mercator](https://github.com/openwsn-berkeley/mercator).

```
git clone https://github.com/openwsn-berkeley/mercator.git
```

5. Navegar a la carpeta *mercator* e instalar los requerimientos:

```
pip install -r requirements.txt --user
```



