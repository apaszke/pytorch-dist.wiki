# Hello! Those instructions are out-dated!

**Instructions below might be significantly out-dated. If you're willing to use `torch.distributed` with PyTorch then go for the official upstream PyTorch (https://github.com/pytorch/pytorch) because this is where this package is now developed.**

---

Tested on:

- Debian 8.6.0 amd64 with Python 3.4
- Ubuntu 16.10 amd64 with Python 3.5.2
- Ubuntu 17.04 amd64 with Python 3.5.3

# Using Python 3

## `tl;dr`

```bash
sudo apt-get update
sudo apt-get -y install git
sudo apt-get -y install build-essential \
    ccache \
    cmake \
    mpich \
    python3-dev \
    python3-pip &
git clone https://github.com/apaszke/pytorch-dist/ &
wait

cat << 'EOF' >> ~/.bashrc
export CC="ccache gcc"
export CXX="ccache g++"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$HOME/pytorch-dist/torch/lib"
EOF
. ~/.bashrc

sudo pip3 install virtualenv
virtualenv venv
source venv/bin/activate

cd pytorch-dist

git clone https://github.com/facebookincubator/gloo torch/lib/gloo

pip3 install -r requirements.txt
WITH_DISTRIBUTED=1 python setup.py build_deps
WITH_DISTRIBUTED=1 python setup.py develop
cd torch/lib/THD
./build.sh
```

## Install build dependencies

### Essentials

```bash
sudo apt-get update
sudo apt-get install git build-essential
```

### `ccache`

```bash
sudo apt-get install ccache
export CC="ccache gcc"
export CXX="ccache g++"
```

### CMake

The default CMake version in Debian's repositories is too old.

Ubuntu 16.10 has version 3.5.2 and it works fine.

```bash
wget https://cmake.org/files/v3.7/cmake-3.7.0.tar.gz
tar xf cmake-3.7.0.tar.gz
rm cmake-3.7.0.tar.gz
cd cmake-3.7.0
./bootstrap
make
sudo make install
cd ..
```

## Install THD dependencies

### Gloo

```bash
cd pytorch-dist
git clone https://github.com/facebookincubator/gloo torch/lib/gloo
```

### MPI implementation

```bash
sudo apt-get install mpich
```

## Set up Python

```bash
sudo apt-get install python3-dev python3-pip
```

### Set up virtual environment

```bash
sudo pip3 install virtualenv
virtualenv venv
source venv/bin/activate
```

## Install PyTorch

```bash
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$HOME/pytorch-dist/torch/lib"

git clone https://github.com/apaszke/pytorch-dist/
cd pytorch-dist
pip3 install -r requirements.txt
WITH_DISTRIBUTED=1 python3 setup.py build_deps
WITH_DISTRIBUTED=1 python3 setup.py develop
```