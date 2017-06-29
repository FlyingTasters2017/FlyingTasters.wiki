
Step 1: Install Debian OS on your PC if you do not have one yet. Debian Stretch is the recommended OS. 
        Download the iso file: debian-stretch-DI-rc5-i386-xfce-CD-1.iso from https://cdimage.debian.org/mirror/cdimage/stretch_di_rc5/i386/iso-cd/ 
        Create a bootable USB drive using this iso file. 
        

Step 2: Once the installation of the OS is complete, use the following commands one after the other to install taste. 

1. git clone https://gitrepos.estec.esa.int/taste/taste-setup.git tool-src
2. cd tool-src
3. git checkout crazyflie
4. git submodule init
5. git submodule update
6. ./Update-TASTE.sh