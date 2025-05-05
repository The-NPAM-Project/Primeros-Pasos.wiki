# 1. Requisitos previos

1. Tener un ordenador con ubuntu 22.04 LTS 
2. Instalar terminator (recomendado)
```
sudo apt install terminator

```
![](https://howtoforge.es/media/como-instalar-y-utilizar-terminator-terminal-emulator-en-ubuntu-20-04/upload-2.jpg)

# 2. Instalar ROS2 Humble
1. Seguir las instrucciones de este enlace.
[https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)

2. Para que nuestro equipo reconozca ROS, se debe añadir en el archivo .bashrc (script de inicio para nuevas terminales)
Ir al Directorio /home, Ctrl+H (ver archivos ocultos), abrir .bashrc con Text Editor y añadir al final:
```
source /opt/ros/humble/setup.bash
```


# 3. Crear el workspace de ROS

1. Abrir un terminal nuevo.
```
mkdir–p ~/ros2_ws/src
```
Este comando nos crear en home una carpeta que se llama ros2_ws y dentro de esta otra carpeta "src"

2. Ahora hay que hacer el build del  ws con el siguiente comando. ¡Es muy importante ejecurtarlo desde la carpeta origen del workspace, en el caso de este workspace la carpeta origen es /home/ros2_ws ! 
```
cd/ ros2_ws 
```
```
colcon build --symlink-install
```
Nota: --symlink-install sirve para no tener que volver a ejecutar este comando cada vez que hacemos cambio al codido de archivos python. Para archivos en C++ hay que hacer colcon build cada vez que hacemos cambios.

3. Añadir a bash.rc la siguiente linea debajo de la que hemos añadido antes.
```
 source ~/ros2_ws/install/local_setup.bash
```

4. Estructura final del ws

![image](https://github.com/user-attachments/assets/095c1f1d-3c13-49ce-bda6-b8d080de7ae4)


# 4. Crear paquetes de ros2

1.  Ya que tenemos nuestro espacio de trabajo creado previamente, vamos a la carpeta src

```
cd ~/ros2_ws/src
```


