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



