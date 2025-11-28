# ROS2 – Control del Robot Kinova Gen3 Lite + Visión ArUco

Este repositorio contiene los paquetes desarrollados para controlar el robot **Kinova Gen3 Lite** en ROS2, incluyendo:

- Nodo para detección de marcadores ArUco y publicación de la pose relativa.
- Nodo para el control del robot y movimientos personalizados.
- Integración con la API de `ros2_kortex`.

⚠️ **IMPORTANTE**  
El paquete oficial `ros2_kortex` NO está incluido en este repositorio porque pesa más de 25 MB y GitHub no lo permite.  
**Debe instalarse por separado siguiendo las instrucciones oficiales.**

---

# 📥 1. Instalación del paquete oficial `ros2_kortex`

Antes de usar este repositorio, debes instalar el paquete oficial de Kinova:

🔗 Repositorio oficial:  
https://github.com/Kinovarobotics/ros2_kortex

### **Pasos oficiales (resumen):**

```bash
sudo apt install python3-colcon-common-extensions python3-vcstool


export COLCON_WS=~/workspace/ros2_kortex_ws
mkdir -p $COLCON_WS/src
cd $COLCON_WS
git clone https://github.com/Kinovarobotics/ros2_kortex.git src/ros2_kortex
vcs import src --skip-existing --input src/ros2_kortex/ros2_kortex.$ROS_DISTRO.repos
vcs import src --skip-existing --input src/ros2_kortex/ros2_kortex-not-released.$ROS_DISTRO.repos

cd $COLCON_WS
colcon build
source install/setup.bash

