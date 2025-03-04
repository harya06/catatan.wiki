# 1. Instalasi CMake
### CMake adalah alat untuk mengelola build proyek di berbagai platform, terutama untuk proyek C/C++.

### Jika belum terinstall, jalankan perintah berikut di terminal:


`sudo apt-get update`
`sudo apt-get install cmake`
### Cek apakah CMake sudah terinstal dengan menjalankan:

`cmake --version`
# 2. Struktur Proyek dengan CMake
### Misalkan kita memiliki proyek dengan struktur berikut:

`my_project/`
`│── CMakeLists.txt`
`│── src/`
`│   ├── main.cpp`
`│   ├── other.cpp`
`│── include/`
`│   ├── other.h`
# 3. Membuat File CMakeLists.txt
### Buat file CMakeLists.txt di dalam folder proyek dengan isi sebagai berikut:

`cmake_minimum_required(VERSION 3.10)`
`project(MyProject)`

`set(CMAKE_CXX_STANDARD 11)`

`include_directories(include)`

`add_executable(my_project src/main.cpp src/other.cpp)`

# 4. Build Proyek dengan CMake
## (a) Masuk ke Folder Proyek
`cd my_project`
## (b) Buat Folder build untuk Build
`mkdir build`
`cd build`
## (c) Jalankan CMake untuk Generate Makefile
`cmake ..`
### Jika sukses, CMake akan menghasilkan Makefile di dalam folder build.

## (d) Jalankan make untuk Kompilasi
`make`
### Hasil build akan menghasilkan file my_project di dalam folder build.

## (e) Jalankan Program
`./my_project`

# 5. Membersihkan Hasil Build
### Jika ingin menghapus hasil build sebelumnya, jalankan perintah berikut:


`rm -rf build`
`mkdir build`
`cd build`
`cmake ..`
`make`