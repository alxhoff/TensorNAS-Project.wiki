# Setup

## Dependencies

```
sudo pacman -S python-pip python-virtualenv

sudo pacman -S boost graphviz doxygen ncurses zlib texinfo unzip dtc tree gcc

sudo pacman -S ninja
```

Clone [mlonmcu](https://github.com/tum-ei-eda/mlonmcu.git).

```
git clone https://github.com/tum-ei-eda/mlonmcu.git
```

Install requirements

```
cd mlonmcu
python3 -m pip install -r requirements.txt
python3 -m pip install tflite 
```

Install python package 

```
python3 -m pip install mlonmcu
```

## Setting up MLonMCU venv

From the `mlonmcu` repo run

```
mlonmcu init
```

Making sure to select that a venv should be created automatically. This will create one in `$HOME/.config/mlonmcu/environments/default/.venv`.

Install dependencies for venv.

```
source $HOME/.config/mlonmcu/environments/default/.venv/bin/activate
python -m pip install -r ipynb/requirements.txt
python -m pip install deap tqdm
```

Next generate the `requirements_addition.txt` by running 
```
mlonmcu setup -g
```
then install additional pip requirements for the venv, run

```
python -m pip install -r $MLONMCU_HOME/requirements_addition.txt
```
