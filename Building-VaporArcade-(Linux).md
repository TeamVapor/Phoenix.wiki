Here you will find the details to 

1). Install dependencies for VaporArcade and sub repositories.
requires libsdl2, libsamplerate, and libquazip

`apt install libsdl2-dev libsamplerate0-dev libquazip-dev`

2.) Briefly discuss setup for QBS/Qt

if you dont have Qt5 and QBS installed, it is probably easiest to use packages from your distribution.

`apt install qt5-default`

and QBS is installed in qtcreator

`apt install qtcreator`

3.) Discuss building VaporArcade (run QBS!)
   - open Qt Creator and configure your kits [Adding Kits](http://doc.qt.io/qtcreator/creator-targets.html)
   - open the top level project located in the root project directory phoenix-vapor.qbs
   - press build

4.) Meta Data deploy and initial configuration after compilation.
   .... meta data....
