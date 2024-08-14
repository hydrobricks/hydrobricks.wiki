# How to build hydrobricks

There are different ways to build hydrobricks:
* To work on the Python code, you should install it in editable mode (first instructions)
* To build a Python wheel without installing development tools, use cibuildwheel (second instructions)
* If you want to build the C++ core only, follow the instructions of the last section.

## Build the Python module in editable mode

To build hydrobricks, you need:
* A C++ compiler (GCC, Visual Studio)
* CMake
* Python 3

Install requirements:
```shell
pip install wheel setuptools
```

Get Conan package manager (v1; install somewhere where the build process can find it) and setup the default profile:
```shell
pip install conan==1.*
conan profile new default --detect --force

# On Linux:
conan profile update settings.compiler.libcxx=libstdc++11 default
```

Add GitLab as a remote and set additional options:
```shell
conan remote add gitlab https://gitlab.com/api/v4/packages/conan
conan config set general.revisions_enabled=1
```

Create a Python virtual environment and activate it
```shell
python -m venv ~/venv_hb
# On Linux:
source ~/venv_hb/bin/activate
# On Windows
source ~\venv_hb\Scripts\activate
```

From the hydrobricks directory:

```shell
pip install -e .
```

Test the package:
```shell
pip install -r python/requirements.txt
pytest ./python/tests/
```


## Build a Python wheel with cibuildwheel

To build hydrobricks wheel, you need:
* Python 3
* Docker

If you haven't installed docker, you can install [Docker Desktop](https://www.docker.com/products/docker-desktop/) on Windows, or follow these instructions on Linux (example for Ubuntu):
```shell
sudo snap install docker

# Allow your user to user docker (you might need to reboot)
sudo groupadd docker
sudo usermod -aG docker ${USER}
```

Create a Python virtual environment and activate it
```shell
python -m venv ~/venv_hb
source ~/venv_hb/bin/activate
```

Install cibuildwheel
```shell
pip install cibuildwheel
```

Install cibuildwheel
```shell
pip install cibuildwheel
```

Build hydrobricks for your Python version (``python --version``). For example, for Python 3.11 under Linux:
```shell
cd hydrobricks
cibuildwheel --only cp311-manylinux_x86_64
```

You can also build it for Windows:
```shell
# Selecting the platform
cibuildwheel --platform windows
# Selecting a specific target:
cibuildwheel --only cp38-win_amd64
```

## Build the C++ core only

To build hydrobricks core, you need:
* A C++ compiler (GCC, Visual Studio)
* CMake
* Python 3

### Dependencies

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
conan install .. -s build_type=Debug --build=missing -pr:b=default
```

### Build with CMake

Configure and build (set the desired build type: Debug or Release, for example):
```
cmake .. -DCMAKE_BUILD_TYPE=Debug
cmake --build . --config Debug
```
