Welcome to the uROS-2025 wiki!

Esta guía te ayudará a configurar un entorno de desarrollo para micro-ROS (uROS) en Ubuntu 22.04 LTS, orientado a programar placas ESP32 desde el Arduino IDE. Además, incluye la instalación del micro-ROS Agent, necesario para ejecutar y hacer pruebas con código cargado en la placa.

# Requisitos previos

* Ubuntu 22.04 LTS

* ROS 2 Humble instalado y funcionando

* Arduino IDE (probado en la versión 1.8)

# Configuración del ESP32 en el Arduino IDE
1. Abre las preferencias del IDE.
2. En "Gestor de URLs Adicionales para Tarjetas", añade:


```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```


3. Luego, ve al Gestor de placas y busca e instala “ESP32 by Espressif Systems”.

# Problemas comunes: Driver para ESP32

Si tu sistema no reconoce el puerto serial de la placa, instala el driver CP210x USB to UART:
```
https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads
```
# Instalación de micro-ROS Agent
1. Source de ROS2 (debería estar en .bashrc si instalaste ROS2 correctamente)
```
source /opt/ros/humble/setup.bash
```

2. Crear espacio de trabajo (seguir instrucciones de pildora pull ROS de David Orbea)

```
export COLCON_WS=~/workspaces/uROS
mkdir -p $COLCON_WS/src

```
3. Clonar repositorio de micro-ROS
clonar rama humble
```
git clone -b $ROS_DISTRO https://github.com/micro-ROS/micro_ros_setup.git src/micro_ros_setup
```

4. Instalar rosdep y dependencias
```
sudo apt install python3-rosdep2
```
```
sudo apt update && rosdep update
rosdep install --from-paths src --ignore-src -y
```
5. Instalar pip (si no lo tienes)
```
sudo apt-get install python3-pip
```
6. Compilar el workspace
```
colcon build
```
y añadir esta linea en bash.rc
```
source install/local_setup.bash
```
7.  Crear y compilar el agente
```
ros2 run micro_ros_setup create_agent_ws.sh
ros2 run micro_ros_setup build_agent.sh
```
8. Añadir source al archivo .bashrc
```
echo "source ~/microros_ws/install/local_setup.bash" >> ~/.bashrc
source ~/.bashrc
```
# Añadir librerías de micro-ROS al Arduino IDE

1. Descarga la librería desde [micro_ros_arduino (Releases)](https://github.com/micro-ROS/micro_ros_arduino/releases).
```
https://github.com/micro-ROS/micro_ros_arduino/releases
```
2. Elige la rama Humble.

descarga la librería y extrae el archivo descargado en :

   /home/tu_usuario/Arduino/libraries/

3. Reinicia el Arduino IDE.

Los ejemplos estarán disponibles en el arduino IDE en:
Archivo → Ejemplos → micro_ros_arduino

# Verificación: Cargar y ejecutar un ejemplo micro-ROS

1. Cargar el código en la ESP32 desde el Arduino IDE

Elige uno de los ejemplos disponibles de micro-ROS.

2. Ejecutar el micro-ROS Agent en un terminal
```
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0
```
Asegúrate de reemplazar /dev/ttyUSB0 con el puerto correcto donde está conectada tu placa.

3. En otro terminal, comprobar los topics activos
```
ros2 topic list
```
Deberías ver el nodo publicado por la ESP32.