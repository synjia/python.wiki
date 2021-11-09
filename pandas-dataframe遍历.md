dataframe遍历
---
1.优先使用numpy数组操作！不能数组操作的时候用列表构造！  
2.能用at/iat就不用loc/iloc，能用apply就不用迭代，能用数组操作就不用其他方法。  
3.运行速度：np数组操作 > pd数组操作 >>> np列表构造 = pd列表构造 >>> for循环+at > pd(分片).apply > pd.apply >>> pd.iterrows > for循环+iloc  
```
# aaa + bbb
# python 循環 + iloc 定位
def method0_sum(DF):
    for i in range(len(DF)):
        DF.iloc[i,4] = DF.iloc[i,0] + DF.iloc[i,1]

# python 循環 + iat 定位
def method1_sum(DF):
    for i in range(len(DF)):
        DF.iat[i,4] = DF.iat[i,0] + DF.iat[i,1]

# pandas.DataFrame.iterrows() 迭代器
def method2_sum(DF):
    for index, rows in DF.iterrows():
        rows['eee'] = rows['aaa'] + rows['bbb']

# pandas.DataFrame.apply 迭代
def method3_sum(DF):
    DF['eee'] = DF.apply(lambda x: x.aaa + x.bbb, axis=1)

# pandas.DataFrame.apply 迭代 + 只讀兩列
def method4_sum(DF):
    DF['eee'] = DF[['aaa','bbb']].apply(lambda x: x.aaa + x.bbb, axis=1)
    
# 列表構造
def method5_sum(DF):
    DF['eee'] = [ a+b for a,b in zip(DF['aaa'],DF['bbb']) ]

# pandas 數組操作
def method6_sum(DF):
    DF['eee'] = DF['aaa'] + DF['bbb']

# numpy 數組操作
def method7_sum(DF):
    DF['eee'] = DF['aaa'].values + DF['bbb'].values
```
