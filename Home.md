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
<br>
<br>

rosdep を使うために ROS2 インストール後に最初にやっておく。
```
sudo rosdep init
rosdep update
```
<br>
<br>

ROS2 では Python の環境は Ubuntu の python3-* パッケージをインストールします。<br>
パッケージがない場合には uv や pip を使います。<br>
その場合でもシステムとユーザとユーザ仮想環境の選択肢があります。<br>
ここでは uv で仮想環境 myenv を作ります。<br>

uv のインストール
```
curl -LsSf https://astral.sh/uv/install.sh |sh
```
<br>
<br>

先に必要なパッケージを入れておきます。<br>
オリジナルの Humble ではソースコードからインストールしていますが、Jazzy では
パッケージで大丈夫です。
```
sudo apt install libproj-dev
sudo apt install libpcl-dev
```
<br>
<br>

Hokuyou Navigation 2 のインストール<br>
directory は ~/ros2_workspace/hnav2 としますが名前は適宜変えてください。

```
mkdir ros2_workspace
cd    ros2_workspace
mkdir hnav2
cd    hnav2
mkdir src
cd    src
git clone https://github.com/Hokuyo-aut/hokuyo_rsf.git
git clone --recursive https://github.com/Hokuyo-aut/hokuyo_navigation2.git
cd ..
rosdep update
rosdep install --from-paths src/hokuyo_navigation2 --ignore-src -r -y
# またはこちら(Ubuntu 24.04 以外を使っている場合）
# rosdep install --from-paths src/hokuyo_navigation2 --ignore-src -r -y --rosdistro jazzy --os=ubuntu:noble
cd ..
```
<br>
<br>

追加インストール install additional packages from APT.<br>
rosdep の操作でですでに入っている場合もあります。
```
sudo apt install -y ros-jazzy-tf-transformations ros-jazzy-joint-state-publisher ros-jazzy-robot-state-publisher
sudo apt install -y python3-flask python3-cbor2 apt search python3-gevent python3-gevent-websocket python3-matplotlib
sudo apt install -y python3-numpy python3-pathos python3-pillow python3-pymongo python3-pyproj python3-pyqt5 python3-pyqt5.sip
sudo apt install -y python3-pytest  python3-recommonmark python3-scipy python3-setuptools python3-simplejson
sudo apt install -y python3-six python3-tornado python3-transforms3d python3-twisted python3-tqdm python3-ujson
sudo apt install -y python3-waitress python3-websockets
sudo apt install -y xdotool
```
<br>
<br>

ROS2 システムと自分の Python 環境を混在させるために仮想環境を作ってインストールします。
仮想環境を保存する directory はわかりやすいように myenv にしてます。好みで変えてください。
システムの Python とシステムにない Python パッケージを共存させるために
python3-full をインストールしておき、仮想環境をさくせいするときに
オプション --system-site-packages を指定します。

```
sudo apt install python3-full
uv venv myenv --system-site-packages
. myenv/bin/activate
uv pip install ahrs
uv pip install flask-sockets
uv pip install open3d
uv pip install pyridescence
```
<br>
<br>

ROSでビルドしてくれない hokuyo_slam_ros2 を予めつくります。
```
cd ~/ros2_workspace/hnav2/src/hokuyo_navigation2/hokuyo_slam_ros2
cmake -S . -B build 
cmake --build build
cd ../../..
pwd
# <home>/ros2_workspace/hnav2
```
<br>
<br>

全体をビルドする前にファイルを修正します。<br>
次の２つのファイルのif (NOT WIN32) から始まる4行または5行をコメントアウトしてください。
```
src/hokuyo_navigation2/jsk_visualization/jsk_topic_tools/CMakeLists.txt
```
```
src/hokuyo_navigation2/jsk_visualization/jsk_rviz_plugins/CMakeLists.txt
```
コメントにしたところ
```
#if (NOT WIN32)
#  ament_environment_hooks(
#    "${ament_cmake_package_templates_ENVIRONMENT_HOOK_LIBRARY_PATH}")
#endif()
```
```
#if (NOT WIN32)
#  ament_environment_hooks(
#    "${ament_cmake_package_templates_ENVIRONMENT_HOOK_LIBRARY_PATH}"
#  )
#endif()
```
<br>
<br>

jazzy でヘッダファイルの拡張子が .h から .hpp になっているファイルがありますので
インクルードしている側を修正します。
<br>
ファイル1
```
src/hokuyo_navigation2/jsk_visualization/jsk_rviz_plugins/src/overlay_image_display.cpp
```
cv_bridge/cv_bridge.h を cv_bridge/cv_bridge.hpp にする。<br>
修正前
```
#include <cv_bridge/cv_bridge.h>
```
修正後
```
//#include <cv_bridge/cv_bridge.h>
#include <cv_bridge/cv_bridge.hpp>
```
<br><br>

ファイル2
```
src/hokuyo_navigation2/hokuyo_navigation2/src/pointcloud_transform_for_loc.cpp
```
tf2_sensor_msgs/tf2_sensor_msgs.h を tf2_sensor_msgs/tf2_sensor_msgs.hpp にする。<br>
修正前
```
#include <tf2_sensor_msgs/tf2_sensor_msgs.h>
```
修正後
```
//#include <tf2_sensor_msgs/tf2_sensor_msgs.h>
#include <tf2_sensor_msgs/tf2_sensor_msgs.hpp>
```
<br><br>

追加修正として、rosbridge_suite は apt パッケージを使います。
```
cd ~/ros2_workspace/hnav2/src/hokuyo_navigation2
rm -rf rosbridge_suite
sudo apt install ros-jazzy-rosbridge-server
```
<br><br>

rosbrige 関連の修正の続き。
```
~/ros2_workspace/hnav2/src/.../vizanti_server/CMakeLists.txt
```
つぎのように書き換え
<br>NG
```
find_package(rosbridge_suite REQUIRED)
```
<br>OK
```
find_package(rosbridge_server REQUIRED)
find_package(rosbridge_library REQUIRED)
find_package(rosapi REQUIRED)
```

全体のビルド

```
mkdir src/hokuyo_navigation2/hokuyo_navigation2/map
mkdir src/hokuyo_navigation2/hokuyo_navigation2/rosbag
mkdir src/hokuyo_navigation2/hokuyo_navigation2/waypoints
colcon build
colcon build --symlink-install --packages-select hokuyo_navigation2 lio_nav2_bringup simple_fastlio_localization

```

<br><br>


実行時に問題になる箇所の修正。humble としていている部分は jazzy にする。
<br>
ファイル
```
./src/hokuyo_navigation2/hokuyo_navigation2/scripts/setup_ros_env.sh
```
 humble を jazzy に書き換える。
```
#source /opt/ros/humble/setup.bash
source /opt/ros/jazzy/setup.bash
```
<br>
<br>

us pip instlal で、numpy 2 が入っていたら削除する。python3-numpy の方を使う。
こちらは numpy 1.x

```
uv pip list | egrep numpy
uv pip uninstall numpy
```
<br>
<br>



実行
```
./src/hokuyo_navigation2/hokuyo_navigation2/scripts/start_server.sh
```
<br>

ブラウザでアクセス
```
http://localhost:5050/
```