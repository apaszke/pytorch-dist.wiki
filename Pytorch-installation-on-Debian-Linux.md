```sh
sudo apt-get update
sudo apt-get install git build-essential cmake
sudo apt-get python3-venv python-yaml python-dev
git clone https://github.com/apaszke/pytorch-dist/
pyvenv venv
source venv/bin/activate
cd pytorch-dist
pip install -r requirement.txt
pip install .
```