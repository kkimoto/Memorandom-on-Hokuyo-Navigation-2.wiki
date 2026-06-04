Hokuyo Navigation 2 を jazzy で動かすためのメモ<br>
  https://github.com/Hokuyo-aut/hokuyo_navigation2<br>
  Hokuyo Navigation2 はここ。<br>
  https://github.com/Hokuyo-aut/hokuyo_navigation2 <br>

Install ROS2 Jazzy<br>
  Follow the jazzy installation page.<br>
  ROS2 Jazzy の公式ページに従って Jazzy をインストールします。<br>
  https://docs.ros.org/en/jazzy/Installation.html

```
locale  # check for UTF-8
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
locale  # verify settings


# make workspace
mkdir ws_hokuyo_navigation2
mkdir ws_hokuyo_navigation2/src
sudo apt update && sudo apt install curl -y
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F'"' '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb

sudo apt update && sudo apt install ros-dev-tools

sudo apt update
sudo apt upgrade

sudo apt install ros-jazzy-desktop
source /opt/ros/jazzy/setup.bash
```

