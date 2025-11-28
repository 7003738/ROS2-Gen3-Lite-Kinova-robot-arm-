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
```
```bash
export COLCON_WS=~/workspace/ros2_kortex_ws
mkdir -p $COLCON_WS/src
cd $COLCON_WS
git clone https://github.com/Kinovarobotics/ros2_kortex.git src/ros2_kortex
vcs import src --skip-existing --input src/ros2_kortex/ros2_kortex.$ROS_DISTRO.repos
vcs import src --skip-existing --input src/ros2_kortex/ros2_kortex-not-released.$ROS_DISTRO.repos
```
```bash
cd $COLCON_WS
colcon build
source install/setup.bash
```
## 📦 Instalación de los paquetes adicionales del repositorio

Después de instalar `ros2_kortex` siguiendo la guía oficial de Kinova, descarga los paquetes incluidos en este repositorio.

En este repositorio encontrarás tres carpetas comprimidas:

- **aruco_detector.zip**
- **robot_gui.zip**
- **ros2_kortex_vision.zip**

Descárgalas desde este repositorio y luego descomprímelas dentro de tu workspace de ROS2:

```bash
cd ~/ros2_ws/src
unzip aruco_detector.zip
unzip robot_gui.zip
unzip ros2_kortex_vision.zip
```

Después de descomprimirlas, verifica que las carpetas hayan quedado correctamente ubicadas:
```bash
ls ~/ros2_ws/src
```
Deberías ver:
```bash
aruco_detector
robot_gui
ros2_kortex_vision
ros2_kortex (si ya lo instalaste antes)
```

Finalmente, compila todo el workspace:
```bash
cd ~/ros2_ws
colcon build --symlink-install
```

Y recuerda refrescar el entorno:
```bash
source install/setup.bash
```

# 🦾 Control del Robot Kinova Gen3 Lite – Guía Completa

## ⚠️ Requisito de Conectividad
Para que el robot pueda recibir comandos, es **obligatorio** que la comunicación se realice por **cable Ethernet**.

Puedes conectarlo de dos formas:

### ✔ Opción 1: Conexión directa
Computador ↔️ Cable Ethernet ↔️ Robot  
IP del robot por defecto: **192.168.1.10**

### ✔ Opción 2: Ambos conectados al mismo módem
Robot → módem  
Computador → módem  
El robot **solo acepta comandos si ambos están en la misma red**.

---

## 🛠 Conexión a la movilidad y simulación del robot

### 🖥 Terminal 1.1
```bash
cd ~/ros2_ws
source install/setup.bash
ros2 launch kortex_bringup gen3_lite.launch.py robot_ip:=192.168.1.10
```

### Terminal 1.2 – Prueba de movilidad manual
```bash
ros2 topic pub /joint_trajectory_controller/joint_trajectory trajectory_msgs/msg/JointTrajectory "
joint_names: ['joint_1','joint_2','joint_3','joint_4','joint_5','joint_6']
points:
- positions: [0.0, 0.0, -1.4, 0.0, -1.6, 1.5]
  time_from_start: {sec: 3, nanosec: 0}
" -1
```

### 🔧 Compilación del proyecto
```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```
### ▶️ Ejecutar la interfaz gráfica robot_gui
```bash
ros2 run robot_gui robot_gui
```


# 📸 Acceso a la Cámara del Robot Kinova + Detección de Tags ArUco

Para acceder a la cámara del robot Kinova y ejecutar la detección de marcadores ArUco, sigue estos pasos EXACTAMENTE en el orden indicado.

---

### 🟦 **TERMINAL 2.1 — Preparación del Workspace**

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src/
```

Volver al workspace:

```bash
cd ~/ros2_ws/
```

Instalar dependencias:

```bash
rosdep install --from-paths . --ignore-src -r -y
colcon build
```
### 🟩 TERMINAL 2.1 (continuación) — Lanzar la cámara del robot

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch kinova_vision kinova_vision.launch.py
```

Este comando abre el nodo que transmite la cámara del robot Kinova.

### 🟨 TERMINAL 2.2 — Visualizar la cámara

```bash
ros2 run rqt_image_view rqt_image_view
```

En rqt_image_view selecciona el tópico:

```bash
/camera/color/image_raw
```

Deberías ver la cámara del robot.

### 🟥 TERMINAL 2.3 — Compilar y ejecutar ArUco

Compilar únicamente el paquete de ArUco:


```bash
colcon build --packages-select aruco_detector
```

Compilar todo nuevamente:

```bash
colcon build
```

Activar el workspace:

```bash
source install/setup.bash
```

Ver paquetes ejecutables:

```bash
ros2 pkg executables aruco_detector
```

Ejecutar el nodo de detección ArUco:

```bash
ros2 run aruco_detector aruco_pose3d_node
```
