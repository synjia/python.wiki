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
* python安装包：pip --default-timeout=100 install pyspark -i https://pypi.tuna.tsinghua.edu.cn/simple 

**************************************
* python导包： 
	i. 使用同文件夹下文件的类  from .data_cal_ODSplitContex import  ODSplitContex
	ii. python相对文件路径 .  上一级路径 ..  上上一级路径…
        iii. Python 入口文件main.py不能 用相对路径导包