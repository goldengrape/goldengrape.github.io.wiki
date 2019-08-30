# 安装

* ```pip3 install pyqt5```
* ```conda install -c anaconda pyqt```

# 常规导入

```python 
from PyQt5.QtGui import *
from PyQt5.QtWidgets import *
from PyQt5.QtCore import *
import sys
```

# QApplication

* 至少有一个```app=QApplication()```
* event loop监听, 放在最后 ```app.exec_()```

# MainWindow

* 初始化时要运行父类的构造函数.

```python
class Main_Window(QMainWindow):
    def __init__(self, *args, **kwargs):
        super(Main_Window,self).__init__( *args, **kwargs) 
```

* 运行窗口时,要show()出来

``` python
window=Main_Window()
window.show()
```



