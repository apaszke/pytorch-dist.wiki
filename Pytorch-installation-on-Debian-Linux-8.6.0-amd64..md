# Using Python 3

## Install build dependencies

### Essentials

```sh
sudo apt-get update
sudo apt-get install git build-essential
```

### `ccache`

```
sudo apt-get install ccache
export CC="ccache gcc"
export CXX="ccache g++"
```

### `cmake`

The default `cmake` in Debian's repositories is too old.

```
curl -O https://cmake.org/files/v3.7/cmake-3.7.0.tar.gz
tar xf cmake-3.7.0.tar.gz
rm cmake-3.7.0.tar.gz
cd cmake-3.7.0
./bootstrap
make
sudo make install
cd ..
```

## Install THD dependencies

### `ZeroMQ`

#### `libzmq`

```sh
curl -O https://github.com/zeromq/libzmq/releases/download/v4.2.0/zeromq-4.2.0.tar.gz
tar xf zeromq-4.2.0.tar.gz
rm zeromq-4.2.0.tar.gz
cd zeromq-4.2.0
./configure
make
sudo make install
cd ..
```

#### C++ bindings for `libzmq`

```sh
git clone https://github.com/zeromq/cppzmq
sudo cp cppzmq/*.hpp /usr/local/include/
```

### MPI implementation

```sh
sudo apt-get install mpich
```

## Set up Python

```sh
sudo apt-get install python3-venv python3-dev python3-pip
```

### Set up virtual environment

```sh
sudo pip3 install virtualenv
virtualenv venv
source venv/bin/activate
```

## Install PyTorch

```sh
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$HOME/pytorch-dist/torch/lib"

git clone https://github.com/apaszke/pytorch-dist/
cd pytorch-dist
pip3 install -r requirement.txt
python3 setup.py build_deps
sudo python3 setup.py develop
```