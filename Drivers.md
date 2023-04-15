# **Drivers**

## **Required Packages**  
* **pigpio** - https://abyz.me.uk/rpi/pigpio/  
* **CMake** - https://cmake.org/  
* **OpenCV** - https://opencv.org/

## **Introductions**  
### Installing pigpio  
```
sudo apt update
sudo apt install pigpio
```  
As WiringPi has stopped being updated for a long time, and it cannot be installed directly in the Raspberry Pi shop, need to download and unzip it manually. In contrast, pigpio can be downloaded directly from the shop and only needs to be configured in the cmakelists.txt file.
### Installing CMake  
1. check before install  
```
cmake -version
```
If you have install, you can move to opencv part  
2. add following in the terminal
```
sudo apt update
sudo apt install cmake
```
3. check whether you have successfully installed
```
cmake -version
```
### Installing opencv  
This step quite takes a long time, you need to be patient.  
1. Install relevant dependencies
```
sudo apt update
sudo apt install build-essential
sudo apt install cmake libgtk2.0-dev pkg-config libswscale-dev
sudo apt install libjpeg-dev libpng-dev libtiff-dev
```
2. Download source code  
```
git clone https://github.com/opencv/opencv.git
```
3. Create a new build folder for building  
```
cd opencv
mkdir build
cd build
```
4. Use CMake to generate a Makefile
```
cmake ..
```
5. Compile and install OpenCV
```
make -j4
sudo make install
sudo ldconfig
```
Instructions based on:  
https://blog.csdn.net/cqltbe131421/article/details/129699990


