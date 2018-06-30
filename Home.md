Welcome to the ubuntu18.04_deep_learning wiki!
the idea behind this repo is to document needed steps for installation of ubuntu 18.04 
along with common deep-learning libs and relevant drivers

sudo apt-get update
sudo apt-get upgrade

# installing graphic drivers (current version 396)
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
sudo ubuntu-drivers autoinstall

restart and run nvidia-smi to verify installation
# installing cuda and cuda-toolkit

sudo apt install nvidia-cuda-toolkit gcc-6




