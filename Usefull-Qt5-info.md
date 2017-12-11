
how to use signals and slots [here](http://doc.qt.io/qt-5/signalsandslots.html)
```c++
QByteArray array;
array.toStdString(); // from Qt5.9 therefore it won't compile on most windows systems.
//Use Instead which needs Qt5.4 to work
QString(array).toStdString();
```