参考[cpp-cheatsheet](https://github.com/mortennobel/cpp-cheatsheet)

# 类

## 分支

```c++
if (条件1){
    do_true1_thing();
}else if (条件){
    do_true2_thing();
}else{
    do_something_else;
}
```

```c++
switch (表达式){
    case 常量1: do_case1_thing; break;
    case 常量2: do_case2_thing; break;
    default: do_default_thing;
}
```
注意switch中，case后面是常量，不是表达式求解；每句后面要跟break。



## 构造函数

### 普通带有参数的构造函数：

在新建类的object时候，要传递参数进去完成初始化。

```c++
// 类定义
class Point{
    Public:
         Point(float xx,float yy);
    Private:
         float x,y;
// 构造函数定义
Point::Point(float xx,float yy){
    x=xx;
    y=yy;
}
```
也可以这样写：

```c++
Point::Point(float xx,float yy):x(xx),y(yy){
}
```

### 默认构造函数：

在新建类的object时候，不传递参数，就可以完成初始化。初始化的值可以在默认构造函数里面设定。

```c++
// 类定义
class Point{
    Public:
         Point();
    Private:
         float x,y;
// 默认构造函数定义
Point::Point(){
    x=0;
    y=0;
}
```

### 复制构造函数

根据另一个obj来创造本obj，要用&传递引用。
```c++
// 类定义
class Point{
    Public:
         Point(Point &p);
    Private:
         float x,y;
// 复制构造函数定义
Point::Point(Point &p){
    x=p.x;
    y=p.y;
}
```

## 前向引用声明

如果需要在某个类的声明之前，引用该类，则应进行前向引用声明

在提供一个完整的类声明之前，不能声明该类的对象，也不能在内联成员函数中使用该类的对象。
当使用前向引用声明时，只能使用被声明的符号，而不能涉及类的任何细节。