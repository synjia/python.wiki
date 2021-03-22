* 在python源文件第一行或者第二行定义加入: 
```
#coding=utf-8  
# -*- coding: UTF-8 -*-  
#!/usr/bin/python 
# -*- coding: utf-8 -*-

```

**************************************
* ValueError: unsupported format character ‘Y’ (0x59) at index 70:  
产生原因:因为python执行的sql中存在类似DATE_FORMAT(MAX(CREATE_TIME), ‘%Y-%m-%d’) 的写法,其中%Y与python的参数%s冲突  
解决方法:将DATE_FORMAT(MAX(CREATE_TIME), ‘%Y-%m-%d’) 修改为DATE_FORMAT(MAX(CREATE_TIME), ‘%%Y-%%m-%%d’) 即可  

**************************************
* python 三元表达式：h = a-b if a>b else a+b

**************************************
* any() & all():  
Any()   :当传入空可迭代对象时返回False，当可迭代对象中有任意一个不为False，则返回True  
All()    :当传入空可迭代对象时返回True，当可迭代对象中有任意一个不为True，则返回False 
 
**************************************
* python安装包：pip --default-timeout=100 install pyspark -i https://pypi.tuna.tsinghua.edu.cn/simple 

* python安装下载包：a 下载whl文件 b 打开‘Anaconda Command Prompt‘ c 命令行窗口pip安装:`pip install 路径+whl文件名`  

**************************************
* python导包：   
a 使用同文件夹下文件的类  from .data_cal_ODSplitContex import  ODSplitContex  
b python相对文件路径 .  上一级路径 ..  上上一级路径...  
c Python 入口文件main.py不能 用相对路径导包
  
**************************************
* copy & deepcopy:  
Deepcopy() 是copy.deepcopy()  和copy(deep=True)是一样的，copy deep参数默认True   
pandas那个链式赋值警告，df单一类型返回视图，多类型返回副本，要修改子df 最好手动copy（默认True）  

**************************************
* Python 表达式运算级别顺序:  
 1 Lambda  #运算优先级最低  
 2 逻辑运算符: or  
 3 逻辑运算符: and  
 4 逻辑运算符:not  
 5 成员测试: in, not in  
 6 同一性测试: is, is not  
 7 比较: <,<=,>,>=,!=,==  
 8 按位或: |  
 9 按位异或: ^  
10 按位与: &  
11 移位: << ,>>  
12 加法与减法: + ,-  
13 乘法、除法与取余: *, / ,%  
14 正负号: +x,-x  
从上到下运算优先级上升  

**************************************
* 使用timeit测试语句执行时间, 对多行则使用%%timeit  

