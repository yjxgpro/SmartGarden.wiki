# This is a gui driver page

## Installing QT in Raspberrypi  
As the Raspberry Pi shop cannot download qt5-default directly now, you need to manually download the various modules  
1. Update the list of packages.
```
sudo apt update
```
2. Install core modules.
```
sudo apt install qtbase5-dev
sudo apt install qtbase5-dev-tools
sudo apt install qt5-qmake
```
3. Install other modules which will be used in the project.
```
sudo apt install libqt5gui5
sudo apt install libqt5network5
```
4. Install developing tools(can be ingnord)
```
sudo apt install qtcreator
```

## Installing QT in Windows  
1. Download from official website  
-https://www.qt.io/download
The compiler needs to be selected for the msvc version during the installation process.  
2. Configuring qt in visual studio
First, install qt tools in visual studio's tools, then you need to close visual studio and wait for the plug-in to install successfully before opening it.
Then click on qt tools in extensions and add the path to the compiler installation.
```
C:\Qt\5.15.2\msvc2019_64\bin
```
3. creator QT project
Right click the item, choose the Properties, then find the qt, and choose modules which needed in the project(we use core, gui, network and widget).  

Instructions based on:  
http://www.360doc.com/content/20/0225/19/27708084_894779060.shtml  
https://blog.csdn.net/jiacheng1991/article/details/127040964  
https://blog.csdn.net/m0_62083249/article/details/124700712  

