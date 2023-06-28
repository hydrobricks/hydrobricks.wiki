# How to build hydrobricks

To build hydrobricks, you need:
* A C++ compiler (GCC, Visual Studio)
* CMake
* Python 3

## Dependencies

Get Conan package manager (v1) and setup the default profile:
```shell
pip install conan==1.*
conan profile new default --detect

# On Linux:
conan profile update settings.compiler.libcxx=libstdc++11 default
```

Add GitLab as a remote and set additional options:
```shell
conan remote add gitlab https://gitlab.com/api/v4/packages/conan
conan config set general.revisions_enabled=1
```

Get or build release libraries:
```shell
mkdir cmake-build-release
cd cmake-build-release
conan install .. -s build_type=Release --build=missing -pr:b=default
```

Get or build debug libraries:
```shell
mkdir cmake-build-debug
cd cmake-build-debug
conan install .. -s build_type=Debug -s compiler.runtime=MDd --build=missing -pr:b=default
```

## Build with CMake

Configure and build (set the desired build type: Debug or Release, for example):
```
cmake .. -DCMAKE_BUILD_TYPE=Debug
cmake --build . --config Debug
```

Install the Python module in “editable” mode
```
pip install -e .
```

## Build Python wheels

Build Python wheels locally:
```shell
# Selecting the platform
cibuildwheel --platform windows
# Selecting a specific target:
cibuildwheel --only cp38-win_amd64
```

Test Python wheels locally:
```shell
import hydrobricks as hb
help(hb.Parameter)
```

Install while developing
```shell
.\venv\Scripts\pip.exe install -e ..
```
