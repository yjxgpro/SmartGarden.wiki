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

## Installing Qt in Windows  
1. Download from official website  
-https://www.qt.io/download

Instructions based on:  
http://www.360doc.com/content/20/0225/19/27708084_894779060.shtml  
https://blog.csdn.net/jiacheng1991/article/details/127040964  

