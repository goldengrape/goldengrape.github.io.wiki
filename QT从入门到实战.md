视频课程地址：https://www.bilibili.com/video/av54523708

1. 创建Qt程序
    1. 名称、路径，不能有中文，不能有空格
    1. 默认创建有窗口类：myWidget, 基类三种选择：
        1. QWidget: 无菜单栏
        1. QMainWindow：有菜单、工具栏、状态栏
        1. QDialog：对话框
1. main()函数：
    1. QApplication a; 应用程序对象，有且只有一个
    1. myWidget w; 实例化窗口对象
    1. w.show(); 显示窗口
    1. return a.exec(); 应用程序对象进入“消息循环”。
1. 按钮控件:
    1. 创建：QPushButton * btn = new QPushButton
    1. 设置父亲 setParent(this)
    1. 设置文本 setText("文字")
    1. 设置位置 move(宽, 高）
    1. 重新指定窗口大小 resize
    1. 设置窗口标题 setWindowTitle
    1. 设置窗口固定大小 setFixedSize
1. 信号和槽
    1. 连接函数 connect()
    1. 参数:
         1. 参数1: 信号的发送者 btn
         1. 参数2: 发送的信号, 发地址, 函数的地址 &QPushButton::clicked
         1. 参数3: 信号的接受者 this
         1. 参数4: 处理的槽函数,还是发地址 &myWidget::close
    1. ```connect(btn,&QPushButton::clicked, this, &myWidget::close);```
1. 自定义信号和槽
    1. 自定义信号： 
         1. 写到signals下
         1. 无返回值：void, 
         1. 需要声明，无需实现，
         1. 可以有参数，可以重载
    1. 自定义槽函数：
         1. 可以写到public、public slot下
         1. 无返回void；
         1. 需要声明，需要实现；
         1. 可以有参数，可以重载；
    1. 触发自定义信号： emit
1. 自定义信号/槽有重载：
    1. 用函数指针，明确指向不同参数的函数地址；
    1. ```void (SomeClass:: *tsignal(QString)) = &SomeClass:somesignal```

 