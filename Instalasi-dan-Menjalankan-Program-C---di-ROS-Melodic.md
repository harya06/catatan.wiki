# Instalasi dan Menjalankan Program C++ di ROS Melodic

## 1️⃣ Instalasi ROS Melodic

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt update
sudo apt install ros-melodic-desktop-full
```

## 2️⃣ Setup ROS & Install Dependensi
```bash
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc
sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential
sudo rosdep init
rosdep update
```

---

# Membuat dan Menjalankan Program C++ di ROS

## 3️⃣ Buat Workspace & Paket ROS
```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws
catkin_make
source devel/setup.bash

cd src
catkin_create_pkg package_name roscpp std_msgs
cd ..
catkin_make
```

Struktur direktori `catkin_ws/src` seharusnya seperti ini:
```bash
catkin_ws/
 ├── src/
 │   ├── CMakeLists.txt  <-- (default dari catkin)
 │   ├── package_name/   <-- (paket baru yang berisi program C++)
 │   │   ├── CMakeLists.txt
 │   │   ├── package.xml
 │   │   ├── src/
 │   │   │   ├── my_program.cpp  <-- (kode program C++)
 │   │   ├── include/
 │   │   │   ├── package_name/  <-- (jika ada header file)

```


---

## 4️⃣ Tambahkan Program C++
Buat file program di `src/`:
```bash
nano ~/catkin_ws/src/package_name/src/my_program.cpp
```
Isi dengan:
```cpp
#include "ros/ros.h"

int main(int argc, char **argv) {
    ros::init(argc, argv, "coba2");
    ros::NodeHandle nh;
    ROS_INFO("Program ROS C++ berhasil dijalankan!");
    ros::spin();
    return 0;
}
```
Simpan dengan **CTRL+X → Y → ENTER**.

---

## 5️⃣ Edit `CMakeLists.txt`
Buka file:
```bash
nano ~/catkin_ws/src/program/CMakeLists.txt
```
Tambahkan:

Isi dari `CMakeLists.txt` default dari catkin:
```bash
# toplevel CMakeLists.txt for a catkin workspace
# catkin/cmake/toplevel.cmake

cmake_minimum_required(VERSION 2.8.3)

set(CATKIN_TOPLEVEL TRUE)

# search for catkin within the workspace
set(_cmd "catkin_find_pkg" "catkin" "${CMAKE_SOURCE_DIR}")
execute_process(COMMAND ${_cmd}
  RESULT_VARIABLE _res
  OUTPUT_VARIABLE _out
  ERROR_VARIABLE _err
  OUTPUT_STRIP_TRAILING_WHITESPACE
  ERROR_STRIP_TRAILING_WHITESPACE
)
if(NOT _res EQUAL 0 AND NOT _res EQUAL 2)
  # searching fot catkin resulted in an error
  string(REPLACE ";" " " _cmd_str "${_cmd}")
  message(FATAL_ERROR "Search for 'catkin' in workspace failed (${_cmd_str}): ${_err}")
endif()

# include catkin from workspace or via find_package()
if(_res EQUAL 0)
  set(catkin_EXTRAS_DIR "${CMAKE_SOURCE_DIR}/${_out}/cmake")
  # include all.cmake without add_subdirectory to let it operate in same scope
  include(${catkin_EXTRAS_DIR}/all.cmake NO_POLICY_SCOPE)
  add_subdirectory("${_out}")

else()
  # use either CMAKE_PREFIX_PATH explicitly passed to CMake as a command line argument
  # or CMAKE_PREFIX_PATH from the environment
  if(NOT DEFINED CMAKE_PREFIX_PATH)
    if(NOT "$ENV{CMAKE_PREFIX_PATH}" STREQUAL "")
      string(REPLACE ":" ";" CMAKE_PREFIX_PATH $ENV{CMAKE_PREFIX_PATH})
    endif()
  endif()

  # list of catkin workspaces
  set(catkin_search_path "")
  foreach(path ${CMAKE_PREFIX_PATH})
    if(EXISTS "${path}/.catkin")
      list(FIND catkin_search_path ${path} _index)
      if(_index EQUAL -1)
        list(APPEND catkin_search_path ${path})
      endif()
    endif()
  endforeach()

  # search for catkin in all workspaces
  set(CATKIN_TOPLEVEL_FIND_PACKAGE TRUE)
  find_package(catkin QUIET
    NO_POLICY_SCOPE
    PATHS ${catkin_search_path}
    NO_DEFAULT_PATH NO_CMAKE_FIND_ROOT_PATH)
  unset(CATKIN_TOPLEVEL_FIND_PACKAGE)

  if(NOT catkin_FOUND)
    message(FATAL_ERROR "find_package(catkin) failed. catkin was neither found in the workspace nor in the CMAKE_PREFIX_PATH. One reason may be that no ROS setup.sh was sourced before.")
  endif()
endif()

catkin_workspace()

```

Isi dari `CMakeLists.txt` dari package_name:
```bash
cmake_minimum_required(VERSION 3.0.2)
project(package_name)

find_package(catkin REQUIRED COMPONENTS
  roscpp
  std_msgs
)

catkin_package()

include_directories(
  ${catkin_INCLUDE_DIRS}
)

add_executable(my_program src/my_program.cpp)
target_link_libraries(my_program ${catkin_LIBRARIES})

```
---

## 6️⃣ Build Ulang Workspace
```bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

---

## 7️⃣ Jalankan Program

Jalankan roscore terlebih dahulu:

```bash
roscore
```
(Jalankan ini di terminal pertama sebelum menjalankan program!)

```bash
rosrun package_name my_program
```
(Ganti package_name dan my_node sesuai program Anda)

Jika muncul **"Program ROS C++ berhasil dijalankan!"**, berarti sukses! 🎉🚀

---
