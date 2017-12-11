
how to use signals and slots [here](http://doc.qt.io/qt-5/signalsandslots.html)
```c++
QByteArray array;

// Don't do that (won't work on Qt < 5.9):
array.toStdString();
// Use this instead (which works on older versions, Qt >= 5.4)
QString(array).toStdString();
```