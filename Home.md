# **Install-TensorFlow-GPU-Ubuntu-18.04**
This is a guide to install TF for GPU on Ubuntu 18.04. We will cover all necesary set up steps to start building your own models.

## Requirements

### Hardware
* Computer with Ubuntu 16.04 or later.
* NVIDIA® GPU card with CUDA® Compute Capability 3.5 or higher.

### Software 
* Python 3.4 or later
* Python pip3
* virtualenv
* CUDA® Toolkit —TensorFlow supports CUDA 9.0.
* NVIDIA® GPU drivers —CUDA 9.0 requires 384.x or higher.
* CUPTI ships with the CUDA Toolkit.
* cuDNN SDK (>= 7.2)

## NVidia and Cuda Installation 
**First**, make sure you have disable the UEFI Secure Boot. If you have it enable you should follow this guide before continue:
**https://wiki.ubuntu.com/UEFI/SecureBoot/DKMS**
### Update your GPU driver
To add the drivers repository to Ubuntu, run the commands below:

`sudo add-apt-repository ppa:graphics-drivers/ppa`

Now that the PPA is installed, run the commands below to install the current latest drivers for your system (you can check the lastest driver version for your GPU on https://www.nvidia.com/Download/index.aspx, in this case we are going to install NVidia 390):

`sudo apt update`

`sudo apt install nvidia-390`

you can check if the nvidia driver was correctly installed by typing the next command:

`nvidia-settings`

it should display a configuration window to your GPU.

## Python Dependencies
If you are using Ubuntu 18.04 you should have installed by default Python 3.6. By the way you can check the dependencies typing the next commands from the terminal. 

`python3 --version`

`pip3 --version`

`virtualenv --version`

If you already have it you can skip this step. Otherwise, type the next commands:

`sudo apt update`

`sudo apt install python3-dev python3-pip`

`sudo pip3 install -U virtualenv`

