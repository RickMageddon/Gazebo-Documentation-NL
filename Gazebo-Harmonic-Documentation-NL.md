# Gazebo Harmonic - Complete Documentatie (tot nu toe!)
## DEZE DOCUMENTATIE BESTAAD UIT INFO VAN GEBRUIKERS, OUDE DOCUMENTATIE, REDDIT POSTS EN TRANEN! HET KAN FOUTEN BEVATTEN, ZO JA, GRAAG AANPASSEN

## 📋 Inhoudsopgave
1. [Wat is Gazebo Harmonic?](#wat-is-gazebo-harmonic)
2. [Installatie](#installatie)
3. [Architectuur](#architectuur)
4. [Je eerste stappen](#je-eerste-stappen)
5. [Robot bouwen](#robot-bouwen)
6. [GUI gebruiken](#gui-gebruiken)
7. [Sensoren](#sensoren)
8. [ROS Integratie](#ros-integratie)
9. [Werelden maken](#werelden-maken)
10. [Plugins](#plugins)
11. [Troubleshooting](#troubleshooting)

---

## 🚀 Wat is Gazebo Harmonic?

**Gazebo Harmonic** is de 8e versie van Gazebo en een **Long Term Support (LTS)** release die ondersteund wordt van **september 2023 tot september 2028**.

### ✨ Kernfeatures:
- **3D robotsimulatie** met realistische fysica
- **Modulaire architectuur** met plugins
- **Client-server model** voor betere prestaties  
- **ROS 2 integratie** voor robotica development
- **SDFormat** voor robot/wereld beschrijvingen
- **Cross-platform**: Ubuntu, macOS, Windows

### 📦 Bibliotheek Versies (Harmonic):
| Bibliotheek | Versie |
|-------------|--------|
| gz-cmake | 3.x |
| gz-common | 5.x |
| gz-fuel-tools | 9.x |
| gz-sim | 8.x |
| gz-gui | 8.x |
| gz-launch | 7.x |
| gz-math | 7.x |
| gz-msgs | 10.x |
| gz-physics | 7.x |
| gz-plugin | 2.x |
| gz-rendering | 8.x |
| gz-sensors | 8.x |
| gz-tools | 2.x |
| gz-transport | 13.x |
| gz-utils | 2.x |
| sdformat | 14.x |

---

## 💾 Installatie

### Ubuntu (Aanbevolen)

#### Ondersteunde versies:
- **Ubuntu 22.04 (Jammy)** ⭐
- **Ubuntu 24.04 (Noble)** ⭐

#### Stap-voor-stap installatie:

```bash
# 1. Update systeem en installeer tools
sudo apt-get update
sudo apt-get install curl lsb-release gnupg

# 2. Voeg Gazebo repository toe
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] https://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null

# 3. Installeer Gazebo Harmonic
sudo apt-get update
sudo apt-get install gz-harmonic
```

#### Test installatie:
```bash
gz sim shapes.sdf
```

### Andere platforms:
- **macOS**: Zie [installatie guide](https://gazebosim.org/docs/harmonic/install_osx/)
- **Windows**: Zie [installatie guide](https://gazebosim.org/docs/harmonic/install_windows/)

### Deïnstalleren:
```bash
sudo apt remove gz-harmonic && sudo apt autoremove
```

---

## 🐳 Docker Setup

### 🎯 Waarom Docker voor Gazebo?

Docker biedt vele voordelen voor Gazebo ontwikkeling:
- **Consistente omgeving** over verschillende systemen
- **Isolatie** van dependencies
- **Gemakkelijke deployment** en sharing
- **Verschillende ROS versies** parallel draaien
- **Clean development** environment

### 📦 Docker Images

#### Officiële Gazebo Images
```bash
# Gazebo Harmonic met Ubuntu 22.04
docker pull gazebo:harmonic-ubuntu22.04

# Gazebo met ROS 2 Jazzy
docker pull osrf/ros:jazzy-desktop-full
```

#### Custom Dockerfile voor Gazebo + ROS 2

```dockerfile
# Dockerfile.gazebo-ros2
FROM osrf/ros:jazzy-desktop-full

# Install Gazebo Harmonic
RUN apt-get update && apt-get install -y \
    curl \
    lsb-release \
    gnupg \
    && rm -rf /var/lib/apt/lists/*

# Add Gazebo repository
RUN curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] https://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" > /etc/apt/sources.list.d/gazebo-stable.list

# Install Gazebo Harmonic and ROS-Gazebo bridge
RUN apt-get update && apt-get install -y \
    gz-harmonic \
    ros-jazzy-ros-gz \
    ros-jazzy-ros-gz-bridge \
    ros-jazzy-ros-gz-sim \
    ros-jazzy-ros-gz-interfaces \
    python3-pip \
    nano \
    vim \
    git \
    && rm -rf /var/lib/apt/lists/*

# Install additional Python packages
RUN pip3 install \
    opencv-python \
    matplotlib \
    numpy \
    pandas

# Create workspace
RUN mkdir -p /workspace/src
WORKDIR /workspace

# Setup ROS environment
RUN echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
RUN echo "source /workspace/install/setup.bash 2>/dev/null || true" >> ~/.bashrc

# Copy entrypoint script
COPY docker-entrypoint.sh /
RUN chmod +x /docker-entrypoint.sh

# Set environment variables
ENV DISPLAY=:0
ENV QT_X11_NO_MITSHM=1
ENV GAZEBO_MODEL_PATH=/workspace/models
ENV GAZEBO_RESOURCE_PATH=/workspace/worlds

ENTRYPOINT ["/docker-entrypoint.sh"]
CMD ["bash"]
```

#### Docker Entrypoint Script

```bash
#!/bin/bash
# docker-entrypoint.sh

set -e

# Source ROS
source /opt/ros/jazzy/setup.bash

# Source workspace if it exists
if [ -f /workspace/install/setup.bash ]; then
    source /workspace/install/setup.bash
fi

# Execute the command
exec "$@"
```

### 🖥️ GUI Support Setup

#### Windows met WSL2

```bash
# 1. Installeer VcXsrv Windows X Server
# Download van: https://sourceforge.net/projects/vcxsrv/

# 2. Start VcXsrv met deze instellingen:
# - Multiple windows
# - Display number: 0
# - Start no client
# - Extra settings: Disable access control (✓)

# 3. Run container met GUI support
docker run -it \
    -e DISPLAY=host.docker.internal:0 \
    -e QT_X11_NO_MITSHM=1 \
    -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
    --name gazebo-container \
    gazebo:harmonic-ubuntu22.04
```

#### Linux Native

```bash
# Allow X11 forwarding
xhost +local:docker

# Run container
docker run -it \
    -e DISPLAY=$DISPLAY \
    -e QT_X11_NO_MITSHM=1 \
    -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
    -v $HOME/.Xauthority:/home/user/.Xauthority:rw \
    --net=host \
    --name gazebo-container \
    gazebo:harmonic-ubuntu22.04

# Reset X11 permissions when done
xhost -local:docker
```

#### macOS

```bash
# 1. Install XQuartz
brew install --cask xquartz

# 2. Start XQuartz and allow network connections
# XQuartz > Preferences > Security > Allow connections from network clients

# 3. Get IP address
IP=$(ifconfig en0 | grep inet | awk '$1=="inet" {print $2}')

# 4. Allow X11 forwarding
xhost + $IP

# 5. Run container
docker run -it \
    -e DISPLAY=$IP:0 \
    -e QT_X11_NO_MITSHM=1 \
    --name gazebo-container \
    gazebo:harmonic-ubuntu22.04
```

### 🚀 Praktische Docker Commands

#### Container starten
```bash
# Build custom image
docker build -f Dockerfile.gazebo-ros2 -t my-gazebo-ros2 .

# Run interactief met GUI
docker run -it \
    -e DISPLAY=host.docker.internal:0 \
    -e QT_X11_NO_MITSHM=1 \
    -v $(pwd)/workspace:/workspace \
    -v $(pwd)/models:/workspace/models \
    -v $(pwd)/worlds:/workspace/worlds \
    -p 11345:11345 \
    --name gazebo-dev \
    my-gazebo-ros2

# Start bestaande container
docker start gazebo-dev

# Exec into running container
docker exec -it gazebo-dev bash
```

#### Container met jouw command
```bash
# Start container
docker run -it \
    -e DISPLAY=host.docker.internal:0 \
    -e QT_X11_NO_MITSHM=1 \
    -v $(pwd):/workspace \
    --name gazebo-container \
    my-gazebo-ros2

# In de container:
source /opt/ros/jazzy/setup.bash
gz sim shapes.sdf
```

### 📁 Volume Mapping

#### Project Structure
```
my-gazebo-project/
├── docker/
│   ├── Dockerfile.gazebo-ros2
│   └── docker-entrypoint.sh
├── workspace/
│   ├── src/
│   │   └── my_robot_package/
│   ├── models/
│   │   └── my_robot/
│   └── worlds/
│       └── my_world.sdf
├── docker-compose.yml
└── scripts/
    ├── start-container.sh
    └── build-workspace.sh
```

#### Docker Compose Setup

```yaml
# docker-compose.yml
version: '3.8'

services:
  gazebo-dev:
    build:
      context: .
      dockerfile: docker/Dockerfile.gazebo-ros2
    container_name: gazebo-harmonic-dev
    environment:
      - DISPLAY=host.docker.internal:0
      - QT_X11_NO_MITSHM=1
      - GAZEBO_MODEL_PATH=/workspace/models
      - GAZEBO_RESOURCE_PATH=/workspace/worlds
    volumes:
      - ./workspace:/workspace
      - ./models:/workspace/models
      - ./worlds:/workspace/worlds
      - /tmp/.X11-unix:/tmp/.X11-unix:rw
    ports:
      - "11345:11345"  # Gazebo transport
      - "11346:11346"  # Additional ports
    stdin_open: true
    tty: true
    command: bash

  ros-bridge:
    extends: gazebo-dev
    container_name: ros-bridge
    depends_on:
      - gazebo-dev
    network_mode: "service:gazebo-dev"
    command: >
      bash -c "
        source /opt/ros/jazzy/setup.bash &&
        ros2 run ros_gz_bridge parameter_bridge /clock@rosgraph_msgs/msg/Clock]gz.msgs.Clock
      "
```

### 🎮 Development Workflow

#### Start Script (start-container.sh)
```bash
#!/bin/bash
# scripts/start-container.sh

# Ensure X11 forwarding works
if [[ "$OSTYPE" == "msys" ]] || [[ "$OSTYPE" == "win32" ]]; then
    echo "Windows detected - make sure VcXsrv is running"
    DISPLAY_VAR="host.docker.internal:0"
elif [[ "$OSTYPE" == "darwin"* ]]; then
    echo "macOS detected - make sure XQuartz is running"
    IP=$(ifconfig en0 | grep inet | awk '$1=="inet" {print $2}')
    xhost + $IP
    DISPLAY_VAR="$IP:0"
else
    echo "Linux detected"
    xhost +local:docker
    DISPLAY_VAR=$DISPLAY
fi

# Start container with GUI support
docker run -it --rm \
    -e DISPLAY=$DISPLAY_VAR \
    -e QT_X11_NO_MITSHM=1 \
    -v $(pwd)/workspace:/workspace \
    -v $(pwd)/models:/workspace/models \
    -v $(pwd)/worlds:/workspace/worlds \
    -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
    -p 11345:11345 \
    --name gazebo-dev \
    my-gazebo-ros2

# Cleanup X11 permissions on Linux
if [[ "$OSTYPE" == "linux-gnu"* ]]; then
    xhost -local:docker
fi
```

#### Build Script (build-workspace.sh)
```bash
#!/bin/bash
# scripts/build-workspace.sh

echo "Building ROS 2 workspace in Docker..."

docker exec -it gazebo-dev bash -c "
    cd /workspace && \
    source /opt/ros/jazzy/setup.bash && \
    colcon build --symlink-install && \
    source install/setup.bash && \
    echo 'Workspace built successfully!'
"
```

### 🔧 Container Management

#### Handige Docker Commands
```bash
# List running containers
docker ps

# List all containers
docker ps -a

# Stop container
docker stop gazebo-dev

# Remove container
docker rm gazebo-dev

# Remove image
docker rmi my-gazebo-ros2

# View container logs
docker logs gazebo-dev

# Copy files to/from container
docker cp file.sdf gazebo-dev:/workspace/worlds/
docker cp gazebo-dev:/workspace/log.txt ./

# Container resource usage
docker stats gazebo-dev
```

#### Multi-container Setup
```bash
# Terminal 1: Start Gazebo
docker exec -it gazebo-dev bash -c "
    source /opt/ros/jazzy/setup.bash && \
    gz sim robot_world.sdf
"

# Terminal 2: Start ROS bridge
docker exec -it gazebo-dev bash -c "
    source /opt/ros/jazzy/setup.bash && \
    ros2 run ros_gz_bridge parameter_bridge /cmd_vel@geometry_msgs/msg/Twist]gz.msgs.Twist
"

# Terminal 3: Run robot controller
docker exec -it gazebo-dev bash -c "
    source /opt/ros/jazzy/setup.bash && \
    cd /workspace && \
    source install/setup.bash && \
    ros2 run my_robot_package robot_controller
"
```

### 🛠️ Troubleshooting Docker Issues

#### GUI Problemen
```bash
# Test X11 forwarding
docker exec -it gazebo-dev bash -c "
    apt-get update && apt-get install -y x11-apps && \
    xclock
"

# Check display variable
docker exec -it gazebo-dev bash -c "echo \$DISPLAY"

# Reset X11 permissions (Linux)
xhost +local:docker
```

#### Performance Issues
```bash
# Run with GPU support (NVIDIA)
docker run -it \
    --gpus all \
    -e DISPLAY=host.docker.internal:0 \
    -e NVIDIA_VISIBLE_DEVICES=all \
    -e NVIDIA_Driver_CAPABILITIES=all \
    my-gazebo-ros2

# Increase shared memory
docker run -it \
    --shm-size=2g \
    -e DISPLAY=host.docker.internal:0 \
    my-gazebo-ros2
```

#### Networking Issues
```bash
# Check Gazebo transport
docker exec -it gazebo-dev bash -c "gz topic -l"

# Test ROS topics
docker exec -it gazebo-dev bash -c "
    source /opt/ros/jazzy/setup.bash && \
    ros2 topic list
"

# Check ports
docker port gazebo-dev
```

### 📋 Complete Workflow Example

```bash
# 1. Setup project
mkdir my-gazebo-docker-project && cd my-gazebo-docker-project
mkdir -p {workspace/src,models,worlds,docker,scripts}

# 2. Create Dockerfile (zie boven)
# 3. Create docker-compose.yml (zie boven)
# 4. Create start script (zie boven)

# 5. Build image
docker build -f docker/Dockerfile.gazebo-ros2 -t my-gazebo-ros2 .

# 6. Start container
./scripts/start-container.sh

# 7. In container - test Gazebo
source /opt/ros/jazzy/setup.bash
gz sim shapes.sdf

# 8. In container - create ROS package
cd /workspace/src
ros2 pkg create my_robot_package --build-type ament_cmake
cd /workspace
colcon build --symlink-install

# 9. Test everything works
source install/setup.bash
ros2 run my_robot_package my_node  # Your custom node
```

### 🎯 Production Deployment

#### Multi-stage Dockerfile
```dockerfile
# Dockerfile.production
FROM osrf/ros:jazzy-desktop-full as builder

# Install dependencies and build workspace
COPY workspace/src /workspace/src
WORKDIR /workspace
RUN apt-get update && apt-get install -y gz-harmonic ros-jazzy-ros-gz
RUN source /opt/ros/jazzy/setup.bash && colcon build --install-base /opt/workspace

FROM osrf/ros:jazzy-desktop-full as runtime

# Copy built workspace
COPY --from=builder /opt/workspace /opt/workspace
RUN apt-get update && apt-get install -y gz-harmonic ros-jazzy-ros-gz

# Setup environment
RUN echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
RUN echo "source /opt/workspace/setup.bash" >> ~/.bashrc

CMD ["bash"]
```

Deze Docker setup geeft je een **complete ontwikkelomgeving** voor Gazebo Harmonic met ROS 2 Jazzy in een container! 🐳✨

---

## 🏗️ Architectuur

Gazebo Harmonic gebruikt een **client-server architectuur** met twee hoofdprocessen:

### 🖥️ Backend Server Process
- **Entity-Component-System (ECS)** architectuur
- Voert fysica, sensors, en andere systemen uit
- Bevat de **Entity Component Manager (ECM)**
- Draait de **simulatie loop**

**Standaard systemen:**
- `Physics` - Fysica berekeningen
- `UserCommands` - Gebruikerscommando's
- `SceneBroadcaster` - Verstuurt scene data naar client

### 🎨 Frontend Client Process (GUI)
- Grafische gebruikersinterface
- Visualisatie met **Gazebo Rendering**
- Plugin-gebaseerd systeem
- Ontvangt scene data van server

### 📡 Communicatie
- **Gazebo Transport**: Berichten tussen processen
- **Gazebo Messages**: Gestandaardiseerde berichten
- **Events**: Synchrone communicatie binnen GUI

```
┌─────────────────┐    ┌─────────────────┐
│   GUI CLIENT    │◄──►│ BACKEND SERVER  │
│                 │    │                 │
│ • Rendering     │    │ • Physics       │
│ • User Input    │    │ • Systems       │
│ • Visualization │    │ • ECS           │
└─────────────────┘    └─────────────────┘
         ▲                       ▲
         │                       │
    ┌────▼────┐             ┌────▼────┐
    │ Gazebo  │             │ Gazebo  │
    │Transport│             │Transport│
    └─────────┘             └─────────┘
```

---

## 🎯 Je eerste stappen

### 1. Start Gazebo
```bash
gz sim
```

### 2. Laad een voorbeeld wereld
```bash
gz sim shapes.sdf
```

### 3. Controleer versie
```bash
gz sim --versions
```

### 4. Forceer specifieke versie
```bash
gz sim --force-version 8.0.0 shapes.sdf
```

### 5. Basis commando's
```bash
# Lijst beschikbare werelden
gz sim --list

# Help
gz sim --help

# Run in headless mode (geen GUI)
gz sim -s shapes.sdf
```

---

## 🤖 Robot bouwen

### SDFormat Basis

**SDFormat (SDF)** is het XML-formaat voor het beschrijven van robots en werelden.

### 🌍 Basis Wereld Template

```xml
<?xml version="1.0" ?>
<sdf version="1.10">
    <world name="my_world">
        <!-- Fysica instellingen -->
        <physics name="1ms" type="ignored">
            <max_step_size>0.001</max_step_size>
            <real_time_factor>1.0</real_time_factor>
        </physics>
        
        <!-- Verplichte plugins -->
        <plugin filename="gz-sim-physics-system" 
                name="gz::sim::systems::Physics">
        </plugin>
        <plugin filename="gz-sim-user-commands-system" 
                name="gz::sim::systems::UserCommands">
        </plugin>
        <plugin filename="gz-sim-scene-broadcaster-system" 
                name="gz::sim::systems::SceneBroadcaster">
        </plugin>

        <!-- Zon (verlichting) -->
        <light type="directional" name="sun">
            <cast_shadows>true</cast_shadows>
            <pose>0 0 10 0 0 0</pose>
            <diffuse>0.8 0.8 0.8 1</diffuse>
            <specular>0.2 0.2 0.2 1</specular>
            <direction>-0.5 0.1 -0.9</direction>
        </light>

        <!-- Grond -->
        <model name="ground_plane">
            <static>true</static>
            <link name="link">
                <collision name="collision">
                    <geometry>
                        <plane>
                            <normal>0 0 1</normal>
                        </plane>
                    </geometry>
                </collision>
                <visual name="visual">
                    <geometry>
                        <plane>
                            <normal>0 0 1</normal>
                            <size>100 100</size>
                        </plane>
                    </geometry>
                    <material>
                        <ambient>0.8 0.8 0.8 1</ambient>
                        <diffuse>0.8 0.8 0.8 1</diffuse>
                        <specular>0.8 0.8 0.8 1</specular>
                    </material>
                </visual>
            </link>
        </model>
    </world>
</sdf>
```

### 🚗 Eenvoudige Robot (Auto)

```xml
<model name='vehicle_blue' canonical_link='chassis'>
    <pose relative_to='world'>0 0 0 0 0 0</pose>
    
    <!-- Chassis (hoofdlichaam) -->
    <link name='chassis'>
        <pose relative_to='__model__'>0.5 0 0.4 0 0 0</pose>
        
        <!-- Massa eigenschappen -->
        <inertial>
            <mass>1.14395</mass>
            <inertia>
                <ixx>0.095329</ixx>
                <ixy>0</ixy>
                <ixz>0</ixz>
                <iyy>0.381317</iyy>
                <iyz>0</iyz>
                <izz>0.476646</izz>
            </inertia>
        </inertial>
        
        <!-- Visueel (hoe het eruit ziet) -->
        <visual name='visual'>
            <geometry>
                <box>
                    <size>2.0 1.0 0.5</size>
                </box>
            </geometry>
            <material>
                <ambient>0.0 0.0 1.0 1</ambient>
                <diffuse>0.0 0.0 1.0 1</diffuse>
                <specular>0.0 0.0 1.0 1</specular>
            </material>
        </visual>
        
        <!-- Collision (fysica) -->
        <collision name='collision'>
            <geometry>
                <box>
                    <size>2.0 1.0 0.5</size>
                </box>
            </geometry>
        </collision>
    </link>

    <!-- Linker wiel -->
    <link name='left_wheel'>
        <pose relative_to="chassis">-0.5 0.6 0 -1.5707 0 0</pose>
        <inertial>
            <mass>1</mass>
            <inertia>
                <ixx>0.043333</ixx>
                <ixy>0</ixy>
                <ixz>0</ixz>
                <iyy>0.043333</iyy>
                <iyz>0</iyz>
                <izz>0.08</izz>
            </inertia>
        </inertial>
        <visual name='visual'>
            <geometry>
                <cylinder>
                    <radius>0.4</radius>
                    <length>0.2</length>
                </cylinder>
            </geometry>
            <material>
                <ambient>1.0 0.0 0.0 1</ambient>
                <diffuse>1.0 0.0 0.0 1</diffuse>
                <specular>1.0 0.0 0.0 1</specular>
            </material>
        </visual>
        <collision name='collision'>
            <geometry>
                <cylinder>
                    <radius>0.4</radius>
                    <length>0.2</length>
                </cylinder>
            </geometry>
        </collision>
    </link>

    <!-- Rechter wiel -->
    <link name='right_wheel'>
        <pose relative_to="chassis">-0.5 -0.6 0 -1.5707 0 0</pose>
        <inertial>
            <mass>1</mass>
            <inertia>
                <ixx>0.043333</ixx>
                <ixy>0</ixy>
                <ixz>0</ixz>
                <iyy>0.043333</iyy>
                <iyz>0</iyz>
                <izz>0.08</izz>
            </inertia>
        </inertial>
        <visual name='visual'>
            <geometry>
                <cylinder>
                    <radius>0.4</radius>
                    <length>0.2</length>
                </cylinder>
            </geometry>
            <material>
                <ambient>1.0 0.0 0.0 1</ambient>
                <diffuse>1.0 0.0 0.0 1</diffuse>
                <specular>1.0 0.0 0.0 1</specular>
            </material>
        </visual>
        <collision name='collision'>
            <geometry>
                <cylinder>
                    <radius>0.4</radius>
                    <length>0.2</length>
                </cylinder>
            </geometry>
        </collision>
    </link>

    <!-- Zwenkwiel frame -->
    <frame name="caster_frame" attached_to='chassis'>
        <pose>0.8 0 -0.2 0 0 0</pose>
    </frame>

    <!-- Zwenkwiel -->
    <link name='caster'>
        <pose relative_to='caster_frame'/>
        <inertial>
            <mass>1</mass>
            <inertia>
                <ixx>0.016</ixx>
                <ixy>0</ixy>
                <ixz>0</ixz>
                <iyy>0.016</iyy>
                <iyz>0</iyz>
                <izz>0.016</izz>
            </inertia>
        </inertial>
        <visual name='visual'>
            <geometry>
                <sphere>
                    <radius>0.2</radius>
                </sphere>
            </geometry>
            <material>
                <ambient>0.0 1 0.0 1</ambient>
                <diffuse>0.0 1 0.0 1</diffuse>
                <specular>0.0 1 0.0 1</specular>
            </material>
        </visual>
        <collision name='collision'>
            <geometry>
                <sphere>
                    <radius>0.2</radius>
                </sphere>
            </geometry>
        </collision>
    </link>

    <!-- JOINTS (verbindingen tussen onderdelen) -->
    
    <!-- Linker wiel joint -->
    <joint name='left_wheel_joint' type='revolute'>
        <pose relative_to='left_wheel'/>
        <parent>chassis</parent>
        <child>left_wheel</child>
        <axis>
            <xyz expressed_in='__model__'>0 1 0</xyz>
            <limit>
                <lower>-1.79769e+308</lower>
                <upper>1.79769e+308</upper>
            </limit>
        </axis>
    </joint>

    <!-- Rechter wiel joint -->
    <joint name='right_wheel_joint' type='revolute'>
        <pose relative_to='right_wheel'/>
        <parent>chassis</parent>
        <child>right_wheel</child>
        <axis>
            <xyz expressed_in='__model__'>0 1 0</xyz>
            <limit>
                <lower>-1.79769e+308</lower>
                <upper>1.79769e+308</upper>
            </limit>
        </axis>
    </joint>

    <!-- Zwenkwiel joint -->
    <joint name='caster_wheel' type='ball'>
        <parent>chassis</parent>
        <child>caster</child>
    </joint>
</model>
```

### 🎮 Robot bewegen

Voor beweging moet je een **diff-drive plugin** toevoegen:

```xml
<plugin filename="gz-sim-diff-drive-system" 
        name="gz::sim::systems::DiffDrive">
    <left_joint>left_wheel_joint</left_joint>
    <right_joint>right_wheel_joint</right_joint>
    <wheel_separation>1.2</wheel_separation>
    <wheel_radius>0.4</wheel_radius>
    <odom_publish_frequency>1</odom_publish_frequency>
    <topic>cmd_vel</topic>
</plugin>
```

---

## 🖥️ GUI gebruiken

### 🎯 Interface Overzicht

De Gazebo GUI bestaat uit verschillende onderdelen:

#### Top Toolbar
- **Menu knop** (☰): Bestand opslaan, configuraties
- **Plugins knop** (🧩): Beschikbare plugins

#### Vorm Knoppen
- **Sphere** 🔵: Bol invoegen
- **Box** ⬜: Kubus invoegen  
- **Cylinder** 🛢️: Cilinder invoegen
- **Light** 💡: Verlichting toevoegen

#### Transform Controls
- **Select** 👆: Objecten selecteren
- **Translate** ➡️: Objecten verplaatsen
- **Rotate** 🔄: Objecten roteren
- **Scale** 📏: Objecten schalen

### 🎮 Besturing

#### Muis Controls:
- **Linker klik**: Object selecteren
- **Rechter klik**: Context menu
  - Move to: Centreer op object
  - Follow: Volg object
  - Remove: Verwijder object
  - Copy/Paste: Kopiëren/plakken
  - View: Visualisatie opties

#### Camera Controls:
- **Linker klik + slepen**: Camera bewegen
- **Rechter klik + slepen**: Zoom in/uit
- **Scroll wiel**: Zoom in/uit
- **Scroll wiel klik + slepen**: Camera roteren
- **Shift + linker klik + slepen**: Camera roteren

#### Playback Controls:
- **▶️ Play**: Start/pauzeer simulatie  
- **📐 Steps**: Stap-voor-stap uitvoering
- **🔄 Reset**: Reset simulatie
- **📊 RTF**: Real Time Factor weergave

### 🔧 Handige Plugins

#### Entity Tree
- Toont alle objecten in de simulatie
- Hiërarchische weergave van links/joints
- Multi-selectie met Ctrl

#### Component Inspector  
- Eigenschappen van geselecteerde objecten
- Real-time waarden weergave

#### Grid Config
- Grid zichtbaarheid aanpassen
- Cell size, positie en kleuren

#### World Control
- Simulatie controles
- Time factor instellingen

---

## 📡 Sensoren

Gazebo Harmonic ondersteunt verschillende sensoren met complete code voorbeelden:

### 📷 Camera Sensor

#### SDF Configuratie
```xml
<sensor name="camera" type="camera">
    <pose>0 0 0.3 0 0 0</pose>
    <camera>
        <horizontal_fov>1.047</horizontal_fov>
        <image>
            <width>320</width>
            <height>240</height>
            <format>R8G8B8</format>
        </image>
        <clip>
            <near>0.1</near>
            <far>100</far>
        </clip>
    </camera>
    <always_on>1</always_on>
    <update_rate>30</update_rate>
    <visualize>true</visualize>
    <topic>camera</topic>
</sensor>
```

#### C++ Camera Subscriber
```cpp
// camera_subscriber.cc
#include <gz/msgs.hh>
#include <gz/transport.hh>
#include <iostream>
#include <opencv2/opencv.hpp>

//////////////////////////////////////////////////
void cb(const gz::msgs::Image &_msg)
{
    std::cout << "Received image with dimensions: " 
              << _msg.width() << " x " << _msg.height() << std::endl;
    
    // Convert Gazebo image to OpenCV Mat
    cv::Mat image(_msg.height(), _msg.width(), CV_8UC3);
    std::memcpy(image.data, _msg.data().c_str(), _msg.data().size());
    
    // Convert RGB to BGR for OpenCV
    cv::cvtColor(image, image, cv::COLOR_RGB2BGR);
    
    // Display image
    cv::imshow("Gazebo Camera", image);
    cv::waitKey(1);
    
    // Save image (optional)
    static int counter = 0;
    if (counter % 30 == 0) { // Save every 30 frames
        cv::imwrite("camera_" + std::to_string(counter) + ".jpg", image);
    }
    counter++;
}

//////////////////////////////////////////////////
int main(int argc, char **argv)
{
    gz::transport::Node node;
    std::string topic = "/camera";
    
    // Subscribe to camera topic
    if (!node.Subscribe(topic, &cb))
    {
        std::cerr << "Error subscribing to topic [" << topic << "]" << std::endl;
        return -1;
    }
    
    std::cout << "Subscribed to [" << topic << "]" << std::endl;
    
    // Keep the node alive
    gz::transport::waitForShutdown();
    
    return 0;
}
```

#### Python Camera Subscriber
```python
#!/usr/bin/env python3
# camera_subscriber.py
import gz.transport13 as transport
import gz.msgs10.image_pb2 as image_msg
import cv2
import numpy as np

class CameraSubscriber:
    def __init__(self):
        self.node = transport.Node()
        self.topic = "/camera"
        
        # Subscribe to camera topic
        if not self.node.subscribe(image_msg.Image, self.topic, self.camera_callback):
            print(f"Error subscribing to topic [{self.topic}]")
            return
        
        print(f"Subscribed to [{self.topic}]")
    
    def camera_callback(self, msg):
        print(f"Received image: {msg.width}x{msg.height}")
        
        # Convert to numpy array
        img_data = np.frombuffer(msg.data, dtype=np.uint8)
        image = img_data.reshape((msg.height, msg.width, 3))
        
        # Convert RGB to BGR for OpenCV
        image = cv2.cvtColor(image, cv2.COLOR_RGB2BGR)
        
        # Display image
        cv2.imshow("Gazebo Camera", image)
        cv2.waitKey(1)

if __name__ == "__main__":
    subscriber = CameraSubscriber()
    
    try:
        # Keep node alive
        while True:
            pass
    except KeyboardInterrupt:
        print("Shutting down...")
```

### 📡 Lidar Sensor

#### SDF Configuratie
```xml
<sensor name="lidar" type="gpu_lidar">
    <pose>0 0 1.0 0 0 0</pose>
    <topic>lidar</topic>
    <update_rate>10</update_rate>
    <lidar>
        <scan>
            <horizontal>
                <samples>640</samples>
                <resolution>1</resolution>
                <min_angle>-1.396263</min_angle>
                <max_angle>1.396263</max_angle>
            </horizontal>
            <vertical>
                <samples>16</samples>
                <resolution>1</resolution>
                <min_angle>-0.261799</min_angle>
                <max_angle>0.261799</max_angle>
            </vertical>
        </scan>
        <range>
            <min>0.08</min>
            <max>10.0</max>
            <resolution>0.01</resolution>
        </range>
        <noise>
            <type>gaussian</type>
            <mean>0.0</mean>
            <stddev>0.01</stddev>
        </noise>
    </lidar>
    <always_on>1</always_on>
    <visualize>true</visualize>
</sensor>
```

#### C++ Lidar Subscriber
```cpp
// lidar_subscriber.cc
#include <gz/msgs.hh>
#include <gz/transport.hh>
#include <iostream>
#include <vector>

//////////////////////////////////////////////////
void lidarCallback(const gz::msgs::LaserScan &_msg)
{
    std::cout << "Received lidar scan with " << _msg.ranges_size() << " points" << std::endl;
    
    // Process lidar data
    double angle_min = _msg.angle_min();
    double angle_max = _msg.angle_max();
    double angle_step = _msg.angle_step();
    
    std::vector<double> ranges;
    std::vector<double> intensities;
    
    // Extract ranges and intensities
    for (int i = 0; i < _msg.ranges_size(); ++i)
    {
        ranges.push_back(_msg.ranges(i));
        if (_msg.intensities_size() > i)
            intensities.push_back(_msg.intensities(i));
    }
    
    // Find closest obstacle
    double min_range = *std::min_element(ranges.begin(), ranges.end());
    auto min_it = std::min_element(ranges.begin(), ranges.end());
    int min_index = min_it - ranges.begin();
    double min_angle = angle_min + min_index * angle_step;
    
    std::cout << "Closest obstacle at " << min_range << "m, angle " 
              << min_angle * 180.0 / M_PI << " degrees" << std::endl;
    
    // Convert to Cartesian coordinates (example)
    for (size_t i = 0; i < ranges.size(); i += 10) // Sample every 10th point
    {
        double angle = angle_min + i * angle_step;
        double x = ranges[i] * cos(angle);
        double y = ranges[i] * sin(angle);
        std::cout << "Point " << i << ": (" << x << ", " << y << ")" << std::endl;
    }
}

//////////////////////////////////////////////////
int main(int argc, char **argv)
{
    gz::transport::Node node;
    std::string topic = "/lidar";
    
    if (!node.Subscribe(topic, &lidarCallback))
    {
        std::cerr << "Error subscribing to topic [" << topic << "]" << std::endl;
        return -1;
    }
    
    std::cout << "Subscribed to [" << topic << "]" << std::endl;
    gz::transport::waitForShutdown();
    
    return 0;
}
```

#### Python Lidar Subscriber
```python
#!/usr/bin/env python3
# lidar_subscriber.py
import gz.transport13 as transport
import gz.msgs10.laserscan_pb2 as laserscan_msg
import numpy as np
import matplotlib.pyplot as plt

class LidarSubscriber:
    def __init__(self):
        self.node = transport.Node()
        self.topic = "/lidar"
        
        if not self.node.subscribe(laserscan_msg.LaserScan, self.topic, self.lidar_callback):
            print(f"Error subscribing to topic [{self.topic}]")
            return
        
        print(f"Subscribed to [{self.topic}]")
        
        # Setup matplotlib for real-time plotting
        plt.ion()
        self.fig, self.ax = plt.subplots(subplot_kw=dict(projection='polar'))
        
    def lidar_callback(self, msg):
        print(f"Received lidar scan with {len(msg.ranges)} points")
        
        # Extract data
        ranges = np.array(msg.ranges)
        angles = np.linspace(msg.angle_min, msg.angle_max, len(ranges))
        
        # Filter invalid ranges
        valid_indices = (ranges >= msg.range_min) & (ranges <= msg.range_max)
        ranges = ranges[valid_indices]
        angles = angles[valid_indices]
        
        # Find closest obstacle
        if len(ranges) > 0:
            min_range = np.min(ranges)
            min_index = np.argmin(ranges)
            min_angle = angles[min_index]
            
            print(f"Closest obstacle: {min_range:.2f}m at {np.degrees(min_angle):.1f}°")
            
            # Plot lidar data
            self.ax.clear()
            self.ax.plot(angles, ranges, 'b.')
            self.ax.set_ylim(0, msg.range_max)
            self.ax.set_title('Lidar Scan')
            plt.draw()
            plt.pause(0.01)

if __name__ == "__main__":
    subscriber = LidarSubscriber()
    
    try:
        while True:
            pass
    except KeyboardInterrupt:
        print("Shutting down...")
        plt.close()
```

### 🧭 IMU Sensor

#### SDF Configuratie
```xml
<sensor name="imu_sensor" type="imu">
    <pose>0 0 0.1 0 0 0</pose>
    <always_on>1</always_on>
    <update_rate>1000</update_rate>
    <visualize>true</visualize>
    <topic>imu</topic>
    <imu>
        <angular_velocity>
            <x>
                <noise type="gaussian">
                    <mean>0.0</mean>
                    <stddev>2e-4</stddev>
                </noise>
            </x>
            <y>
                <noise type="gaussian">
                    <mean>0.0</mean>
                    <stddev>2e-4</stddev>
                </noise>
            </y>
            <z>
                <noise type="gaussian">
                    <mean>0.0</mean>
                    <stddev>2e-4</stddev>
                </noise>
            </z>
        </angular_velocity>
        <linear_acceleration>
            <x>
                <noise type="gaussian">
                    <mean>0.0</mean>
                    <stddev>1.7e-2</stddev>
                </noise>
            </x>
            <y>
                <noise type="gaussian">
                    <mean>0.0</mean>
                    <stddev>1.7e-2</stddev>
                </noise>
            </y>
            <z>
                <noise type="gaussian">
                    <mean>0.0</mean>
                    <stddev>1.7e-2</stddev>
                </noise>
            </z>
        </linear_acceleration>
    </imu>
</sensor>
```

#### C++ IMU Subscriber
```cpp
// imu_subscriber.cc
#include <gz/msgs.hh>
#include <gz/transport.hh>
#include <iostream>
#include <gz/math.hh>

//////////////////////////////////////////////////
void imuCallback(const gz::msgs::IMU &_msg)
{
    // Linear acceleration
    auto linear_accel = _msg.linear_acceleration();
    std::cout << "Linear Acceleration: " 
              << "x=" << linear_accel.x() << ", "
              << "y=" << linear_accel.y() << ", "
              << "z=" << linear_accel.z() << std::endl;
    
    // Angular velocity
    auto angular_vel = _msg.angular_velocity();
    std::cout << "Angular Velocity: " 
              << "x=" << angular_vel.x() << ", "
              << "y=" << angular_vel.y() << ", "
              << "z=" << angular_vel.z() << std::endl;
    
    // Orientation (quaternion)
    auto orientation = _msg.orientation();
    std::cout << "Orientation (quat): " 
              << "w=" << orientation.w() << ", "
              << "x=" << orientation.x() << ", "
              << "y=" << orientation.y() << ", "
              << "z=" << orientation.z() << std::endl;
    
    // Convert quaternion to Euler angles
    gz::math::Quaterniond quat(orientation.w(), orientation.x(), 
                               orientation.y(), orientation.z());
    gz::math::Vector3d euler = quat.Euler();
    
    std::cout << "Orientation (RPY): " 
              << "roll=" << euler.X() * 180.0 / M_PI << "°, "
              << "pitch=" << euler.Y() * 180.0 / M_PI << "°, "
              << "yaw=" << euler.Z() * 180.0 / M_PI << "°" << std::endl;
    
    std::cout << "---" << std::endl;
}

//////////////////////////////////////////////////
int main(int argc, char **argv)
{
    gz::transport::Node node;
    std::string topic = "/imu";
    
    if (!node.Subscribe(topic, &imuCallback))
    {
        std::cerr << "Error subscribing to topic [" << topic << "]" << std::endl;
        return -1;
    }
    
    std::cout << "Subscribed to [" << topic << "]" << std::endl;
    gz::transport::waitForShutdown();
    
    return 0;
}
```

### 🌡️ Contact Sensor

#### SDF Configuratie
```xml
<sensor name="contact_sensor" type="contact">
    <contact>
        <collision>collision</collision>
    </contact>
    <always_on>true</always_on>
    <update_rate>100</update_rate>
    <topic>contact</topic>
</sensor>
```

#### C++ Contact Subscriber
```cpp
// contact_subscriber.cc
#include <gz/msgs.hh>
#include <gz/transport.hh>
#include <iostream>

//////////////////////////////////////////////////
void contactCallback(const gz::msgs::Contacts &_msg)
{
    std::cout << "Number of contacts: " << _msg.contact_size() << std::endl;
    
    for (int i = 0; i < _msg.contact_size(); ++i)
    {
        const auto &contact = _msg.contact(i);
        
        std::cout << "Contact " << i << ":" << std::endl;
        std::cout << "  Collision1: " << contact.collision1() << std::endl;
        std::cout << "  Collision2: " << contact.collision2() << std::endl;
        
        // Contact points
        for (int j = 0; j < contact.position_size(); ++j)
        {
            const auto &pos = contact.position(j);
            std::cout << "  Position " << j << ": (" 
                      << pos.x() << ", " << pos.y() << ", " << pos.z() << ")" << std::endl;
        }
        
        // Normal forces
        for (int j = 0; j < contact.normal_size(); ++j)
        {
            const auto &normal = contact.normal(j);
            std::cout << "  Normal " << j << ": (" 
                      << normal.x() << ", " << normal.y() << ", " << normal.z() << ")" << std::endl;
        }
    }
}

//////////////////////////////////////////////////
int main(int argc, char **argv)
{
    gz::transport::Node node;
    std::string topic = "/contact";
    
    if (!node.Subscribe(topic, &contactCallback))
    {
        std::cerr << "Error subscribing to topic [" << topic << "]" << std::endl;
        return -1;
    }
    
    std::cout << "Subscribed to [" << topic << "]" << std::endl;
    gz::transport::waitForShutdown();
    
    return 0;
}
```

### 🎯 Complete Robot met Sensoren

#### robot_with_sensors.sdf
```xml
<?xml version="1.0" ?>
<sdf version="1.10">
    <world name="sensor_world">
        <!-- World setup -->
        <physics name="1ms" type="ignored">
            <max_step_size>0.001</max_step_size>
            <real_time_factor>1.0</real_time_factor>
        </physics>
        
        <plugin filename="gz-sim-physics-system" 
                name="gz::sim::systems::Physics"/>
        <plugin filename="gz-sim-user-commands-system" 
                name="gz::sim::systems::UserCommands"/>
        <plugin filename="gz-sim-scene-broadcaster-system" 
                name="gz::sim::systems::SceneBroadcaster"/>
        <plugin filename="gz-sim-sensors-system"
                name="gz::sim::systems::Sensors">
            <render_engine>ogre2</render_engine>
        </plugin>

        <!-- Light -->
        <light type="directional" name="sun">
            <cast_shadows>true</cast_shadows>
            <pose>0 0 10 0 0 0</pose>
            <diffuse>0.8 0.8 0.8 1</diffuse>
            <specular>0.2 0.2 0.2 1</specular>
            <direction>-0.5 0.1 -0.9</direction>
        </light>

        <!-- Ground -->
        <model name="ground_plane">
            <static>true</static>
            <link name="link">
                <collision name="collision">
                    <geometry>
                        <plane><normal>0 0 1</normal></plane>
                    </geometry>
                </collision>
                <visual name="visual">
                    <geometry>
                        <plane><normal>0 0 1</normal><size>100 100</size></plane>
                    </geometry>
                </visual>
            </link>
        </model>

        <!-- Robot with sensors -->
        <model name='sensor_robot'>
            <pose>0 0 0.5 0 0 0</pose>
            
            <!-- Main body -->
            <link name='base_link'>
                <inertial>
                    <mass>10.0</mass>
                    <inertia>
                        <ixx>1</ixx><ixy>0</ixy><ixz>0</ixz>
                        <iyy>1</iyy><iyz>0</iyz><izz>1</izz>
                    </inertia>
                </inertial>
                
                <visual name='visual'>
                    <geometry>
                        <box><size>1 0.6 0.3</size></box>
                    </geometry>
                    <material>
                        <ambient>0.2 0.2 0.8 1</ambient>
                        <diffuse>0.2 0.2 0.8 1</diffuse>
                    </material>
                </visual>
                
                <collision name='collision'>
                    <geometry>
                        <box><size>1 0.6 0.3</size></box>
                    </geometry>
                </collision>

                <!-- Camera Sensor -->
                <sensor name="camera" type="camera">
                    <pose>0.5 0 0.2 0 0 0</pose>
                    <camera>
                        <horizontal_fov>1.047</horizontal_fov>
                        <image>
                            <width>640</width>
                            <height>480</height>
                            <format>R8G8B8</format>
                        </image>
                        <clip>
                            <near>0.1</near>
                            <far>100</far>
                        </clip>
                    </camera>
                    <always_on>1</always_on>
                    <update_rate>30</update_rate>
                    <visualize>true</visualize>
                    <topic>camera</topic>
                </sensor>

                <!-- Lidar Sensor -->
                <sensor name="lidar" type="gpu_lidar">
                    <pose>0 0 0.4 0 0 0</pose>
                    <topic>lidar</topic>
                    <update_rate>10</update_rate>
                    <lidar>
                        <scan>
                            <horizontal>
                                <samples>360</samples>
                                <resolution>1</resolution>
                                <min_angle>-3.14159</min_angle>
                                <max_angle>3.14159</max_angle>
                            </horizontal>
                        </scan>
                        <range>
                            <min>0.1</min>
                            <max>30.0</max>
                            <resolution>0.01</resolution>
                        </range>
                    </lidar>
                    <always_on>1</always_on>
                    <visualize>true</visualize>
                </sensor>

                <!-- IMU Sensor -->
                <sensor name="imu_sensor" type="imu">
                    <pose>0 0 0.1 0 0 0</pose>
                    <always_on>1</always_on>
                    <update_rate>100</update_rate>
                    <visualize>true</visualize>
                    <topic>imu</topic>
                </sensor>

                <!-- Contact Sensor -->
                <sensor name="contact_sensor" type="contact">
                    <contact>
                        <collision>collision</collision>
                    </contact>
                    <always_on>true</always_on>
                    <update_rate>100</update_rate>
                    <topic>contact</topic>
                </sensor>
            </link>

            <!-- Movement plugin -->
            <plugin filename="gz-sim-diff-drive-system"
                    name="gz::sim::systems::DiffDrive">
                <left_joint>left_wheel_joint</left_joint>
                <right_joint>right_wheel_joint</right_joint>
                <wheel_separation>0.8</wheel_separation>
                <wheel_radius>0.2</wheel_radius>
                <topic>cmd_vel</topic>
            </plugin>

            <!-- Add wheels here (abbreviated for space) -->
        </model>
    </world>
</sdf>
```

### Sensoren activeren

Voeg het sensors systeem toe aan je wereld:

```xml
<plugin filename="gz-sim-sensors-system"
        name="gz::sim::systems::Sensors">
    <render_engine>ogre2</render_engine>
</plugin>
```

---

## 📤 Publishers & Subscribers in Gazebo

### 🏗️ Project Setup

#### CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.5)
project(gazebo_examples)

# Find Gazebo
find_package(gz-cmake3 REQUIRED)
find_package(gz-transport13 REQUIRED)
find_package(gz-msgs10 REQUIRED)
find_package(gz-math7 REQUIRED)

# Optional: OpenCV for image processing
find_package(OpenCV REQUIRED)

# Create executables
add_executable(velocity_publisher src/velocity_publisher.cc)
add_executable(pose_subscriber src/pose_subscriber.cc)
add_executable(sensor_data_logger src/sensor_data_logger.cc)
add_executable(robot_controller src/robot_controller.cc)

# Link libraries
target_link_libraries(velocity_publisher 
    gz-transport13::gz-transport13
    gz-msgs10::gz-msgs10
    gz-math7::gz-math7)

target_link_libraries(pose_subscriber 
    gz-transport13::gz-transport13
    gz-msgs10::gz-msgs10)

target_link_libraries(sensor_data_logger 
    gz-transport13::gz-transport13
    gz-msgs10::gz-msgs10
    ${OpenCV_LIBS})

target_link_libraries(robot_controller 
    gz-transport13::gz-transport13
    gz-msgs10::gz-msgs10
    gz-math7::gz-math7)
```

### 🚀 Velocity Publisher

#### velocity_publisher.cc
```cpp
#include <gz/msgs.hh>
#include <gz/transport.hh>
#include <gz/math.hh>
#include <iostream>
#include <chrono>
#include <thread>

class VelocityPublisher
{
private:
    gz::transport::Node node;
    gz::transport::Node::Publisher cmd_vel_pub;
    
public:
    VelocityPublisher()
    {
        // Create publisher for cmd_vel topic
        cmd_vel_pub = node.Advertise<gz::msgs::Twist>("/cmd_vel");
        
        if (!cmd_vel_pub)
        {
            std::cerr << "Error creating publisher" << std::endl;
            return;
        }
        
        std::cout << "Publisher created for /cmd_vel" << std::endl;
    }
    
    void publishCircularMotion()
    {
        gz::msgs::Twist msg;
        double time = 0.0;
        const double dt = 0.1; // 10 Hz
        
        while (true)
        {
            // Create circular motion
            double linear_vel = 1.0;  // 1 m/s forward
            double angular_vel = 0.5; // 0.5 rad/s rotation
            
            // Set linear velocity
            gz::msgs::Set(msg.mutable_linear(), 
                         gz::math::Vector3d(linear_vel, 0, 0));
            
            // Set angular velocity
            gz::msgs::Set(msg.mutable_angular(), 
                         gz::math::Vector3d(0, 0, angular_vel));
            
            // Publish message
            if (!cmd_vel_pub.Publish(msg))
            {
                std::cerr << "Error publishing message" << std::endl;
                break;
            }
            
            std::cout << "Published: linear=" << linear_vel 
                      << ", angular=" << angular_vel << std::endl;
            
            // Sleep for dt seconds
            std::this_thread::sleep_for(std::chrono::milliseconds(100));
            time += dt;
        }
    }
    
    void publishSquarePattern()
    {
        gz::msgs::Twist msg;
        
        // Square pattern: forward, turn, forward, turn, etc.
        std::vector<std::pair<double, double>> commands = {
            {1.0, 0.0},  // Forward 2 seconds
            {1.0, 0.0},
            {0.0, 1.57}, // Turn 90 degrees (π/2 rad)
            {0.0, 1.57},
            {1.0, 0.0},  // Forward
            {1.0, 0.0},
            {0.0, 1.57}, // Turn
            {0.0, 1.57}
        };
        
        for (const auto& cmd : commands)
        {
            gz::msgs::Set(msg.mutable_linear(), 
                         gz::math::Vector3d(cmd.first, 0, 0));
            gz::msgs::Set(msg.mutable_angular(), 
                         gz::math::Vector3d(0, 0, cmd.second));
            
            cmd_vel_pub.Publish(msg);
            std::cout << "Square pattern: linear=" << cmd.first 
                      << ", angular=" << cmd.second << std::endl;
            
            std::this_thread::sleep_for(std::chrono::seconds(1));
        }
    }
    
    void publishKeyboardControl()
    {
        gz::msgs::Twist msg;
        std::string input;
        
        std::cout << "Keyboard control (w/a/s/d/x to stop, q to quit):" << std::endl;
        
        while (true)
        {
            std::cout << "Enter command: ";
            std::cin >> input;
            
            // Reset velocities
            gz::msgs::Set(msg.mutable_linear(), gz::math::Vector3d(0, 0, 0));
            gz::msgs::Set(msg.mutable_angular(), gz::math::Vector3d(0, 0, 0));
            
            if (input == "w") // Forward
            {
                gz::msgs::Set(msg.mutable_linear(), gz::math::Vector3d(1.0, 0, 0));
            }
            else if (input == "s") // Backward
            {
                gz::msgs::Set(msg.mutable_linear(), gz::math::Vector3d(-1.0, 0, 0));
            }
            else if (input == "a") // Turn left
            {
                gz::msgs::Set(msg.mutable_angular(), gz::math::Vector3d(0, 0, 1.0));
            }
            else if (input == "d") // Turn right
            {
                gz::msgs::Set(msg.mutable_angular(), gz::math::Vector3d(0, 0, -1.0));
            }
            else if (input == "x") // Stop
            {
                // Already set to zero
            }
            else if (input == "q") // Quit
            {
                break;
            }
            
            cmd_vel_pub.Publish(msg);
        }
    }
};

int main(int argc, char **argv)
{
    VelocityPublisher publisher;
    
    if (argc > 1)
    {
        std::string mode = argv[1];
        if (mode == "circle")
        {
            publisher.publishCircularMotion();
        }
        else if (mode == "square")
        {
            publisher.publishSquarePattern();
        }
        else if (mode == "keyboard")
        {
            publisher.publishKeyboardControl();
        }
    }
    else
    {
        std::cout << "Usage: ./velocity_publisher [circle|square|keyboard]" << std::endl;
        publisher.publishKeyboardControl(); // Default mode
    }
    
    return 0;
}
```

### 📍 Pose Subscriber

#### pose_subscriber.cc
```cpp
#include <gz/msgs.hh>
#include <gz/transport.hh>
#include <gz/math.hh>
#include <iostream>
#include <fstream>
#include <iomanip>

class PoseSubscriber
{
private:
    gz::transport::Node node;
    std::ofstream log_file;
    gz::math::Vector3d initial_position;
    bool first_pose = true;
    double total_distance = 0.0;
    gz::math::Vector3d last_position;
    
public:
    PoseSubscriber()
    {
        // Open log file
        log_file.open("robot_trajectory.csv");
        log_file << "timestamp,x,y,z,roll,pitch,yaw,distance_traveled" << std::endl;
        
        // Subscribe to pose topic
        if (!node.Subscribe("/model/vehicle_blue/pose", &PoseSubscriber::poseCallback, this))
        {
            std::cerr << "Error subscribing to pose topic" << std::endl;
            return;
        }
        
        std::cout << "Subscribed to pose topic. Logging to robot_trajectory.csv" << std::endl;
    }
    
    ~PoseSubscriber()
    {
        if (log_file.is_open())
        {
            log_file.close();
        }
    }
    
    void poseCallback(const gz::msgs::Pose &_msg)
    {
        // Extract position
        gz::math::Vector3d position(_msg.position().x(), 
                                   _msg.position().y(), 
                                   _msg.position().z());
        
        // Extract orientation (quaternion to Euler)
        gz::math::Quaterniond quat(_msg.orientation().w(),
                                  _msg.orientation().x(),
                                  _msg.orientation().y(),
                                  _msg.orientation().z());
        gz::math::Vector3d euler = quat.Euler();
        
        // Calculate distance traveled
        if (first_pose)
        {
            initial_position = position;
            last_position = position;
            first_pose = false;
        }
        else
        {
            double segment_distance = position.Distance(last_position);
            total_distance += segment_distance;
            last_position = position;
        }
        
        // Get current time
        auto now = std::chrono::system_clock::now();
        auto timestamp = std::chrono::duration_cast<std::chrono::milliseconds>(
            now.time_since_epoch()).count();
        
        // Log to console
        std::cout << std::fixed << std::setprecision(3);
        std::cout << "Position: (" << position.X() << ", " << position.Y() 
                  << ", " << position.Z() << ")" << std::endl;
        std::cout << "Rotation: (" << euler.X() * 180.0/M_PI << "°, " 
                  << euler.Y() * 180.0/M_PI << "°, " 
                  << euler.Z() * 180.0/M_PI << "°)" << std::endl;
        std::cout << "Distance from start: " << position.Distance(initial_position) 
                  << "m" << std::endl;
        std::cout << "Total distance traveled: " << total_distance << "m" << std::endl;
        std::cout << "---" << std::endl;
        
        // Log to file
        log_file << timestamp << ","
                 << position.X() << "," << position.Y() << "," << position.Z() << ","
                 << euler.X() << "," << euler.Y() << "," << euler.Z() << ","
                 << total_distance << std::endl;
    }
    
    void printStatistics()
    {
        std::cout << "\n=== TRAJECTORY STATISTICS ===" << std::endl;
        std::cout << "Total distance traveled: " << total_distance << " meters" << std::endl;
        std::cout << "Final position distance from start: " 
                  << last_position.Distance(initial_position) << " meters" << std::endl;
    }
};

int main(int argc, char **argv)
{
    PoseSubscriber subscriber;
    
    std::cout << "Press Ctrl+C to stop and show statistics..." << std::endl;
    
    // Keep the subscriber alive
    try 
    {
        gz::transport::waitForShutdown();
    }
    catch (const std::exception& e)
    {
        std::cout << "Shutting down..." << std::endl;
    }
    
    subscriber.printStatistics();
    return 0;
}
```

### 📊 Comprehensive Sensor Data Logger

#### sensor_data_logger.cc
```cpp
#include <gz/msgs.hh>
#include <gz/transport.hh>
#include <gz/math.hh>
#include <iostream>
#include <fstream>
#include <chrono>
#include <iomanip>

class SensorDataLogger
{
private:
    gz::transport::Node node;
    std::ofstream imu_log, lidar_log, camera_log;
    
    // Data storage
    gz::msgs::IMU latest_imu;
    gz::msgs::LaserScan latest_lidar;
    bool has_imu_data = false;
    bool has_lidar_data = false;
    
public:
    SensorDataLogger()
    {
        // Open log files
        imu_log.open("imu_data.csv");
        lidar_log.open("lidar_data.csv");
        camera_log.open("camera_log.txt");
        
        // Write headers
        imu_log << "timestamp,accel_x,accel_y,accel_z,gyro_x,gyro_y,gyro_z,"
                << "orient_w,orient_x,orient_y,orient_z,roll,pitch,yaw" << std::endl;
        
        lidar_log << "timestamp,min_range,max_range,avg_range,num_points" << std::endl;
        
        // Subscribe to topics
        if (!node.Subscribe("/imu", &SensorDataLogger::imuCallback, this))
            std::cerr << "Error subscribing to IMU" << std::endl;
        
        if (!node.Subscribe("/lidar", &SensorDataLogger::lidarCallback, this))
            std::cerr << "Error subscribing to Lidar" << std::endl;
            
        if (!node.Subscribe("/camera", &SensorDataLogger::cameraCallback, this))
            std::cerr << "Error subscribing to Camera" << std::endl;
        
        std::cout << "Sensor data logger started. Logging to CSV files..." << std::endl;
    }
    
    ~SensorDataLogger()
    {
        if (imu_log.is_open()) imu_log.close();
        if (lidar_log.is_open()) lidar_log.close();
        if (camera_log.is_open()) camera_log.close();
    }
    
    void imuCallback(const gz::msgs::IMU &_msg)
    {
        latest_imu = _msg;
        has_imu_data = true;
        
        auto timestamp = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        
        // Extract data
        auto accel = _msg.linear_acceleration();
        auto gyro = _msg.angular_velocity();
        auto orient = _msg.orientation();
        
        // Convert quaternion to Euler
        gz::math::Quaterniond quat(orient.w(), orient.x(), orient.y(), orient.z());
        gz::math::Vector3d euler = quat.Euler();
        
        // Log to file
        imu_log << timestamp << ","
                << accel.x() << "," << accel.y() << "," << accel.z() << ","
                << gyro.x() << "," << gyro.y() << "," << gyro.z() << ","
                << orient.w() << "," << orient.x() << "," << orient.y() << "," << orient.z() << ","
                << euler.X() << "," << euler.Y() << "," << euler.Z() << std::endl;
        
        // Console output (reduced frequency)
        static int imu_counter = 0;
        if (++imu_counter % 50 == 0) // Every 50 messages
        {
            std::cout << "IMU - Accel: (" << std::fixed << std::setprecision(2)
                      << accel.x() << ", " << accel.y() << ", " << accel.z() << ") "
                      << "Gyro: (" << gyro.x() << ", " << gyro.y() << ", " << gyro.z() << ")"
                      << std::endl;
        }
    }
    
    void lidarCallback(const gz::msgs::LaserScan &_msg)
    {
        latest_lidar = _msg;
        has_lidar_data = true;
        
        auto timestamp = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        
        // Analyze lidar data
        double min_range = std::numeric_limits<double>::max();
        double max_range = 0.0;
        double sum_range = 0.0;
        int valid_points = 0;
        
        for (int i = 0; i < _msg.ranges_size(); ++i)
        {
            double range = _msg.ranges(i);
            if (range >= _msg.range_min() && range <= _msg.range_max())
            {
                min_range = std::min(min_range, range);
                max_range = std::max(max_range, range);
                sum_range += range;
                valid_points++;
            }
        }
        
        double avg_range = valid_points > 0 ? sum_range / valid_points : 0.0;
        
        // Log to file
        lidar_log << timestamp << ","
                  << min_range << "," << max_range << "," << avg_range << ","
                  << valid_points << std::endl;
        
        // Console output
        std::cout << "Lidar - Points: " << valid_points 
                  << ", Min: " << std::fixed << std::setprecision(2) << min_range 
                  << "m, Avg: " << avg_range << "m" << std::endl;
        
        // Obstacle detection
        if (min_range < 1.0) // Within 1 meter
        {
            std::cout << "⚠️  OBSTACLE DETECTED at " << min_range << "m!" << std::endl;
        }
    }
    
    void cameraCallback(const gz::msgs::Image &_msg)
    {
        auto timestamp = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        
        // Log camera info
        camera_log << "Timestamp: " << timestamp 
                   << ", Size: " << _msg.width() << "x" << _msg.height()
                   << ", Format: " << _msg.pixel_format_type() << std::endl;
        
        // Console output (reduced frequency)
        static int camera_counter = 0;
        if (++camera_counter % 30 == 0) // Every 30 frames
        {
            std::cout << "Camera - " << _msg.width() << "x" << _msg.height() 
                      << " image received" << std::endl;
        }
    }
    
    void printStatus()
    {
        std::cout << "\n=== SENSOR STATUS ===" << std::endl;
        std::cout << "IMU: " << (has_imu_data ? "✓ Active" : "✗ No data") << std::endl;
        std::cout << "Lidar: " << (has_lidar_data ? "✓ Active" : "✗ No data") << std::endl;
        
        if (has_imu_data)
        {
            auto accel = latest_imu.linear_acceleration();
            std::cout << "Last IMU acceleration magnitude: " 
                      << sqrt(accel.x()*accel.x() + accel.y()*accel.y() + accel.z()*accel.z())
                      << " m/s²" << std::endl;
        }
        
        if (has_lidar_data)
        {
            std::cout << "Last Lidar scan points: " << latest_lidar.ranges_size() << std::endl;
        }
        std::cout << "===================" << std::endl;
    }
};

int main(int argc, char **argv)
{
    SensorDataLogger logger;
    
    // Print status every 10 seconds
    std::thread status_thread([&logger]() {
        while (true) {
            std::this_thread::sleep_for(std::chrono::seconds(10));
            logger.printStatus();
        }
    });
    
    std::cout << "Press Ctrl+C to stop logging..." << std::endl;
    gz::transport::waitForShutdown();
    
    return 0;
}
```

### 🤖 Intelligent Robot Controller

#### robot_controller.cc
```cpp
#include <gz/msgs.hh>
#include <gz/transport.hh>
#include <gz/math.hh>
#include <iostream>
#include <chrono>
#include <thread>

class RobotController
{
private:
    gz::transport::Node node;
    gz::transport::Node::Publisher cmd_vel_pub;
    
    // Sensor data
    gz::msgs::LaserScan latest_lidar;
    gz::msgs::IMU latest_imu;
    bool has_lidar = false;
    bool has_imu = false;
    
    // Control parameters
    double target_linear_vel = 0.5;  // m/s
    double obstacle_threshold = 1.5; // meters
    double turn_speed = 1.0; // rad/s
    
public:
    RobotController()
    {
        // Create publisher
        cmd_vel_pub = node.Advertise<gz::msgs::Twist>("/cmd_vel");
        
        // Subscribe to sensors
        node.Subscribe("/lidar", &RobotController::lidarCallback, this);
        node.Subscribe("/imu", &RobotController::imuCallback, this);
        
        std::cout << "Robot controller initialized" << std::endl;
    }
    
    void lidarCallback(const gz::msgs::LaserScan &_msg)
    {
        latest_lidar = _msg;
        has_lidar = true;
    }
    
    void imuCallback(const gz::msgs::IMU &_msg)
    {
        latest_imu = _msg;
        has_imu = true;
    }
    
    void obstacleAvoidance()
    {
        if (!has_lidar) return;
        
        gz::msgs::Twist cmd_msg;
        
        // Find minimum distance in front sectors
        double min_front_dist = std::numeric_limits<double>::max();
        double min_left_dist = std::numeric_limits<double>::max();
        double min_right_dist = std::numeric_limits<double>::max();
        
        int num_ranges = latest_lidar.ranges_size();
        int front_start = num_ranges * 0.4;   // 40% to 60% is "front"
        int front_end = num_ranges * 0.6;
        int left_start = num_ranges * 0.6;    // 60% to 80% is "left"
        int left_end = num_ranges * 0.8;
        int right_start = num_ranges * 0.2;   // 20% to 40% is "right"
        int right_end = num_ranges * 0.4;
        
        // Analyze front sector
        for (int i = front_start; i < front_end; ++i)
        {
            double range = latest_lidar.ranges(i);
            if (range >= latest_lidar.range_min() && range <= latest_lidar.range_max())
            {
                min_front_dist = std::min(min_front_dist, range);
            }
        }
        
        // Analyze left sector
        for (int i = left_start; i < left_end; ++i)
        {
            double range = latest_lidar.ranges(i);
            if (range >= latest_lidar.range_min() && range <= latest_lidar.range_max())
            {
                min_left_dist = std::min(min_left_dist, range);
            }
        }
        
        // Analyze right sector
        for (int i = right_start; i < right_end; ++i)
        {
            double range = latest_lidar.ranges(i);
            if (range >= latest_lidar.range_min() && range <= latest_lidar.range_max())
            {
                min_right_dist = std::min(min_right_dist, range);
            }
        }
        
        // Decision making
        double linear_vel = 0.0;
        double angular_vel = 0.0;
        
        if (min_front_dist > obstacle_threshold)
        {
            // Path is clear, move forward
            linear_vel = target_linear_vel;
            angular_vel = 0.0;
            std::cout << "Moving forward (front clear: " << min_front_dist << "m)" << std::endl;
        }
        else
        {
            // Obstacle detected, decide turn direction
            linear_vel = 0.1; // Slow down
            
            if (min_left_dist > min_right_dist)
            {
                // Turn left
                angular_vel = turn_speed;
                std::cout << "Turning left (obstacle at " << min_front_dist << "m)" << std::endl;
            }
            else
            {
                // Turn right
                angular_vel = -turn_speed;
                std::cout << "Turning right (obstacle at " << min_front_dist << "m)" << std::endl;
            }
        }
        
        // Emergency stop if very close
        if (min_front_dist < 0.5)
        {
            linear_vel = 0.0;
            std::cout << "🛑 EMERGENCY STOP - Obstacle too close!" << std::endl;
        }
        
        // Publish command
        gz::msgs::Set(cmd_msg.mutable_linear(), gz::math::Vector3d(linear_vel, 0, 0));
        gz::msgs::Set(cmd_msg.mutable_angular(), gz::math::Vector3d(0, 0, angular_vel));
        
        cmd_vel_pub.Publish(cmd_msg);
    }
    
    void wallFollowing()
    {
        if (!has_lidar) return;
        
        gz::msgs::Twist cmd_msg;
        
        // Wall following logic (keep wall on right side)
        double desired_wall_distance = 0.8; // meters
        double front_distance = 0.0;
        double right_distance = 0.0;
        
        int num_ranges = latest_lidar.ranges_size();
        
        // Get front distance (center of scan)
        int front_idx = num_ranges / 2;
        front_distance = latest_lidar.ranges(front_idx);
        
        // Get right distance (quarter of scan)
        int right_idx = num_ranges / 4;
        right_distance = latest_lidar.ranges(right_idx);
        
        double linear_vel = 0.3; // Base speed
        double angular_vel = 0.0;
        
        // Wall following PID-like control
        double wall_error = right_distance - desired_wall_distance;
        angular_vel = -wall_error * 0.5; // Proportional control
        
        // Obstacle avoidance override
        if (front_distance < 1.0)
        {
            linear_vel = 0.0;
            angular_vel = 1.0; // Turn left
            std::cout << "Wall following - turning at corner" << std::endl;
        }
        else
        {
            std::cout << "Wall following - right dist: " << right_distance 
                      << "m, error: " << wall_error << std::endl;
        }
        
        // Publish command
        gz::msgs::Set(cmd_msg.mutable_linear(), gz::math::Vector3d(linear_vel, 0, 0));
        gz::msgs::Set(cmd_msg.mutable_angular(), gz::math::Vector3d(0, 0, angular_vel));
        
        cmd_vel_pub.Publish(cmd_msg);
    }
    
    void run(const std::string& mode)
    {
        std::cout << "Starting robot controller in " << mode << " mode" << std::endl;
        
        while (true)
        {
            if (mode == "obstacle")
            {
                obstacleAvoidance();
            }
            else if (mode == "wall")
            {
                wallFollowing();
            }
            
            std::this_thread::sleep_for(std::chrono::milliseconds(100)); // 10 Hz
        }
    }
};

int main(int argc, char **argv)
{
    std::string mode = "obstacle";
    
    if (argc > 1)
    {
        mode = argv[1];
    }
    
    if (mode != "obstacle" && mode != "wall")
    {
        std::cout << "Usage: ./robot_controller [obstacle|wall]" << std::endl;
        std::cout << "  obstacle: Basic obstacle avoidance" << std::endl;
        std::cout << "  wall: Wall following behavior" << std::endl;
        return 1;
    }
    
    RobotController controller;
    controller.run(mode);
    
    return 0;
}
```

### 🔧 Compilation Instructions

```bash
# Create build directory
mkdir build && cd build

# Configure with CMake
cmake ..

# Compile
make -j4

# Run examples
./velocity_publisher circle
./pose_subscriber
./sensor_data_logger
./robot_controller obstacle
```

### 🐍 Python Equivalents

#### Python Velocity Publisher
```python
#!/usr/bin/env python3
import gz.transport13 as transport
import gz.msgs10.twist_pb2 as twist_msg
import time
import math

class VelocityPublisher:
    def __init__(self):
        self.node = transport.Node()
        self.publisher = self.node.advertise("/cmd_vel", twist_msg.Twist)
        
        if not self.publisher:
            print("Error creating publisher")
            return
        
        print("Publisher created for /cmd_vel")
    
    def publish_circular_motion(self):
        msg = twist_msg.Twist()
        
        while True:
            # Set linear velocity
            msg.linear.x = 1.0
            msg.linear.y = 0.0
            msg.linear.z = 0.0
            
            # Set angular velocity
            msg.angular.x = 0.0
            msg.angular.y = 0.0
            msg.angular.z = 0.5
            
            # Publish
            if not self.publisher.publish(msg):
                print("Error publishing message")
                break
            
            print(f"Published: linear={msg.linear.x}, angular={msg.angular.z}")
            time.sleep(0.1)

if __name__ == "__main__":
    publisher = VelocityPublisher()
    publisher.publish_circular_motion()
```

---

## 🤝 ROS Integratie

### ros_gz_bridge installeren

```bash
sudo apt install ros-humble-ros-gz
```

### 🌉 Bridge Topics

Start de bridge:
```bash
ros2 run ros_gz_bridge parameter_bridge /cmd_vel@geometry_msgs/msg/Twist]gz.msgs.Twist
```

### URDF naar Gazebo

```bash
# Spawn URDF robot
ros2 run ros_gz_sim create -file robot.urdf -name my_robot -x 0 -y 0 -z 1
```

### 📝 Launch File Template  

```xml
<launch>
    <!-- Start Gazebo -->
    <node pkg="ros_gz_sim" exec="gz_sim" name="gz_sim" output="screen">
        <param name="gz_args" value="empty.sdf"/>
    </node>
    
    <!-- Spawn robot -->
    <node pkg="ros_gz_sim" exec="create" name="urdf_spawner" output="screen">
        <param name="file" value="$(find-pkg-share my_robot)/urdf/robot.urdf"/>
        <param name="name" value="my_robot"/>
        <param name="x" value="0"/>
        <param name="y" value="0"/> 
        <param name="z" value="1"/>
    </node>
    
    <!-- Bridge -->
    <node pkg="ros_gz_bridge" exec="parameter_bridge" name="bridge" output="screen">
        <param name="config_file" value="$(find-pkg-share my_robot)/config/bridge.yaml"/>
    </node>
</launch>
```

### 🔗 Bridge Config (bridge.yaml)

```yaml
# Bridge configuration
- ros_topic_name: "cmd_vel"
  gz_topic_name: "cmd_vel"
  ros_type_name: "geometry_msgs/msg/Twist"
  gz_type_name: "gz.msgs.Twist"
  subscriber_queue_size: 5

- ros_topic_name: "odom"
  gz_topic_name: "odom"
  ros_type_name: "nav_msgs/msg/Odometry" 
  gz_type_name: "gz.msgs.Odometry"
  subscriber_queue_size: 5
```

---

## 🌍 Werelden maken

### 🏠 Basis Wereld Structuur

```xml
<?xml version="1.0" ?>
<sdf version="1.10">
    <world name="my_custom_world">
        <!-- Fysica -->
        <physics name="1ms" type="ignored">
            <max_step_size>0.001</max_step_size>
            <real_time_factor>1.0</real_time_factor>
        </physics>
        
        <!-- Verplichte plugins -->
        <plugin filename="gz-sim-physics-system" 
                name="gz::sim::systems::Physics"/>
        <plugin filename="gz-sim-user-commands-system" 
                name="gz::sim::systems::UserCommands"/>
        <plugin filename="gz-sim-scene-broadcaster-system" 
                name="gz::sim::systems::SceneBroadcaster"/>
                
        <!-- Voor sensoren -->
        <plugin filename="gz-sim-sensors-system"
                name="gz::sim::systems::Sensors">
            <render_engine>ogre2</render_engine>
        </plugin>

        <!-- Verlichting -->
        <light type="directional" name="sun">
            <cast_shadows>true</cast_shadows>
            <pose>0 0 10 0 0 0</pose>
            <diffuse>0.8 0.8 0.8 1</diffuse>
            <specular>0.2 0.2 0.2 1</specular>
            <direction>-0.5 0.1 -0.9</direction>
        </light>

        <!-- Grond -->
        <model name="ground_plane">
            <static>true</static>
            <link name="link">
                <collision name="collision">
                    <geometry>
                        <plane>
                            <normal>0 0 1</normal>
                        </plane>
                    </geometry>
                </collision>
                <visual name="visual">
                    <geometry>
                        <plane>
                            <normal>0 0 1</normal>
                            <size>100 100</size>
                        </plane>
                    </geometry>
                    <material>
                        <ambient>0.8 0.8 0.8 1</ambient>
                        <diffuse>0.8 0.8 0.8 1</diffuse>
                        <specular>0.8 0.8 0.8 1</specular>
                    </material>
                </visual>
            </link>
        </model>

        <!-- Modellen toevoegen -->
        <include>
            <uri>model://construction_cone</uri>
            <pose>5 5 0 0 0 0</pose>
        </include>
        
    </world>
</sdf>
```

### 🎭 Actoren (bewegende objecten)

```xml
<actor name="walking_actor">
    <skin>
        <filename>walk.dae</filename>
    </skin>
    <animation name="walking">
        <filename>walk.dae</filename>
        <interpolate_x>true</interpolate_x>
    </animation>
    <script>
        <loop>true</loop>
        <delay_start>0.000000</delay_start>
        <auto_start>true</auto_start>
        <trajectory id="0" type="walking">
            <waypoint>
                <time>0</time>
                <pose>0 2 0 0 0 0</pose>
            </waypoint>
            <waypoint>
                <time>2</time>
                <pose>0 -2 0 0 0 0</pose>
            </waypoint>
            <waypoint>
                <time>4</time>
                <pose>0 2 0 0 0 0</pose>
            </waypoint>
        </trajectory>
    </script>
</actor>
```

---

## 🧩 Plugins

### Server Plugins (Systemen)

#### Fysica Plugin
```xml
<plugin filename="gz-sim-physics-system" 
        name="gz::sim::systems::Physics"/>
```

#### Diff Drive Plugin
```xml
<plugin filename="gz-sim-diff-drive-system" 
        name="gz::sim::systems::DiffDrive">
    <left_joint>left_wheel_joint</left_joint>
    <right_joint>right_wheel_joint</right_joint>
    <wheel_separation>1.2</wheel_separation>
    <wheel_radius>0.4</wheel_radius>
    <topic>cmd_vel</topic>
</plugin>
```

#### Joint Controller Plugin
```xml
<plugin filename="gz-sim-joint-controller-system" 
        name="gz::sim::systems::JointController">
    <joint_name>joint1</joint_name>
    <topic>/joint1/cmd</topic>
</plugin>
```

### GUI Plugins

Beschikbare GUI plugins:
- **Entity Tree**: Object hiërarchie
- **Component Inspector**: Object eigenschappen  
- **Grid Config**: Grid instellingen
- **Transform Control**: Object transformaties
- **World Control**: Simulatie controles
- **Topic Echo**: Topic monitoring
- **Image Display**: Camera beelden
- **Plot**: Data grafieken

---

## ⚡ Geavanceerde Features

### 🎯 Fuel Models

Gazebo Fuel is een online repository met modellen:

```bash
# Model zoeken
gz fuel list -t model

# Model downloaden  
gz fuel download -u https://fuel.gazebosim.org/1.0/OpenRobotics/models/Construction%20Cone
```

In SDF gebruiken:
```xml
<include>
    <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Construction Cone</uri>
</include>
```

### 🔧 Custom Physics

Verschillende physics engines:
- **DART** (standaard)
- **Bullet**
- **ODE**

```xml
<physics name="dart" type="dart">
    <max_step_size>0.001</max_step_size>
    <real_time_factor>1.0</real_time_factor>
</physics>
```

### 🎨 Advanced Rendering

```xml
<plugin filename="gz-sim-sensors-system"
        name="gz::sim::systems::Sensors">
    <render_engine>ogre2</render_engine>
    <background_color>0.8 0.8 0.8</background_color>
    <ambient_light>0.4 0.4 0.4</ambient_light>
</plugin>
```

---

## 🛠️ Troubleshooting

### ❌ Veelvoorkomende Problemen

#### 1. Gazebo start niet
```bash
# Check versie
gz sim --versions

# Check log
gz sim --verbose 4

# Reset configuratie
rm -rf ~/.gz/sim
```

#### 2. Models laden niet
```bash
# Check model pad
echo $GZ_SIM_RESOURCE_PATH

# Voeg pad toe
export GZ_SIM_RESOURCE_PATH=$GZ_SIM_RESOURCE_PATH:/path/to/models
```

#### 3. Sensors werken niet
Zorg dat de sensors plugin geladen is:
```xml
<plugin filename="gz-sim-sensors-system"
        name="gz::sim::systems::Sensors">
    <render_engine>ogre2</render_engine>
</plugin>
```

#### 4. ROS Bridge werkt niet
```bash
# Check ROS versie
ros2 --version

# Check topics
gz topic -l
ros2 topic list

# Test bridge
ros2 run ros_gz_bridge parameter_bridge /clock@rosgraph_msgs/msg/Clock]gz.msgs.Clock
```

#### 5. Performance problemen
```bash
# Reduce real time factor
gz sim -v 4 --iterations 1000

# Use headless mode
gz sim -s world.sdf

# Reduce sensor update rates
```

### 🔍 Debug Tips

#### Verbose logging
```bash
gz sim --verbose 4 world.sdf
```

#### Check loaded plugins
```bash
gz sim --info
```

#### Monitor topics
```bash
gz topic -l
gz topic -e -t /topic_name
```

#### Check model info
```bash
gz model --info
gz model --list
```

---

## 📚 Handige Commands

### Gazebo Commands
```bash
# Start simulatie
gz sim world.sdf

# Headless mode  
gz sim -s world.sdf  

# Force versie
gz sim --force-version 8.0.0 world.sdf

# List topics
gz topic -l

# Echo topic
gz topic -e -t /topic_name

# Model info
gz model --info -m model_name

# Service call
gz service -s /service_name --reqtype type --req 'data'
```

### Bestand Structuur
```
my_gazebo_project/
├── worlds/
│   ├── empty.sdf
│   └── robot_world.sdf
├── models/
│   └── my_robot/
│       ├── model.sdf
│       └── meshes/
├── plugins/
│   └── my_plugin.cc
└── launch/
    └── robot.launch.py
```

---

## 🎉 Conclusie

Met deze complete gids kun je:

✅ **Gazebo Harmonic installeren** op Ubuntu  
✅ **Robots bouwen** met SDFormat  
✅ **GUI effectief gebruiken**  
✅ **Sensoren implementeren**  
✅ **ROS 2 integreren**  
✅ **Custom werelden maken**  
✅ **Plugins gebruiken**  
✅ **Problemen oplossen**  

### 🚀 Volgende Stappen

1. **Experimenteer** met de voorbeelden
2. **Bouw je eigen robot** 
3. **Integreer met ROS 2**
4. **Maak custom plugins**
5. **Deel je modellen** op Fuel

### 📖 Verdere Bronnen

- [Officiële Documentatie](https://gazebosim.org/docs/harmonic/)
- [API Referentie](https://gazebosim.org/api/sim/8/)
- [Community Forum](https://community.gazebosim.org/)
- [GitHub Repository](https://github.com/gazebosim/gz-sim)
- [Tutorial Videos](https://www.youtube.com/c/OpenRobotics)

---

**Happy Simulating! 🤖✨**