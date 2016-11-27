# Using Python 3

```sh
sudo apt-get update
sudo apt-get install git build-essential
sudo apt-get install python3-venv python3-dev python3-pip
sudo apt-get install mpich

# Install ccache.
sudo apt-get install ccache
export CC="ccache gcc"
export CXX="ccache g++"

# Install cmake. The default one in Debian's repositories is pretty old.
curl -O https://cmake.org/files/v3.7/cmake-3.7.0.tar.gz
tar xf cmake-3.7.0.tar.gz
rm cmake-3.7.0.tar.gz
cd cmake-3.7.0
./bootstrap
make
sudo make install
cd ..

# Install the most recent stable zeromq.
curl -O https://github.com/zeromq/libzmq/releases/download/v4.2.0/zeromq-4.2.0.tar.gz
tar xf zeromq-4.2.0.tar.gz
rm zeromq-4.2.0.tar.gz
cd zeromq-4.2.0
./configure
make
sudo make install
cd ..

git clone https://github.com/zeromq/cppzmq
sudo cp cppzmq/*.hpp /usr/local/include/

sudo pip3 install virtualenv
virtualenv venv
source venv/bin/activate

git clone https://github.com/apaszke/pytorch-dist/
cd pytorch-dist
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$HOME/pytorch-dist/torch/lib"
pip3 install -r requirement.txt
python3 setup.py build_deps
sudo python3 setup.py develop
```