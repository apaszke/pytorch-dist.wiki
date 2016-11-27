# Using Python 3

```sh
sudo apt-get update
sudo apt-get install git build-essential cmake ccache
sudo apt-get install python3-venv python-yaml python3-dev
sudo apt-get install mpich

export CC="ccache gcc"
export CXX="ccache g++"
export CPATH="$CPATH:/usr/

pyvenv venv
source venv/bin/activate

git clone https://github.com/apaszke/pytorch-dist/
cd pytorch-dist
pip install -r requirement.txt
python setup.py build_deps
python setup.py develop
```