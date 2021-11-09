dataframe
===

applymap
---
```
#applymap 会对dataframe每个单元格进行操作
df=df.applymap(lambda x:"%.2f" % x)#小数保留2位小数

# applymap 中应用的函数将值本身作为参数传递给函数
df.applymap(type)
```

apply
---
`DataFrame.apply(func, axis=0, raw=False, result_type=None, args=(), **kwds)`  
1.当axis=0时，对每列columns执行指定函数；当axis=1时，对每行row执行指定函数。  
2.无论axis=0还是axis=1，其传入指定函数的默认形式均为Series，可以通过设置raw=True传入numpy数组。  
3.对每个Series执行结果后，会将结果整合在一起返回（若想有返回值，定义函数时需要return相应的值）  
4.result_type=None：{‘expand’, ‘reduce’, ‘broadcast’, None}, 默认 None,expand类似列表转为列，reduce返回序列与expand相反，broadcast保留df原始形状，原索引和列会保留  
5.args=()：func 位置参数；**kwds：func 关键字参数
```
def last_check(df, template_df):
    pass
df = df.apply(last_check, template_df=template_df, axis=1)
```

series
===

apply
---
Series.apply(func, convert_dtype=True, args=(), **kwds)  
1.func：函数，要应用的 Python 函数或 NumPy ufunc   
2.convert_dtype：bool, 默认 True，尝试为所有元素应用函数后的结果找到更好的数据类型。如果为 False，则保留为 dtype=object  
3.args，tuple，在序列值之后传递给 func 的位置参数；**kwds：传递给 func 的其他关键字参数  
4.返回：Series or DataFrame：如果 func 返回一个 Series 对象，结果将是一个 DataFrame  
```
s = pd.Series([1, 2, 3], index=['a', 'b', 'c'])
s.apply(lambda x: x * 2)

# 如果想将结果设为 DataFrame，则返回值作为 Series
s.apply(lambda x: pd.Series([x, x * 2], index=['col1', 'col2']))
```

map
---
```
s = pd.Series([1, 2, 3], index=['a', 'b', 'c'])
# map 的行为与 apply 几乎相同（在map中不能得到 DataFrame）
s.map(lambda x: x * 2)
```

groupBy
===
GroupBy.apply(func, *args, **kwargs)  
1.func：callable，可调用的函数，以数据帧为第一个参数并返回数据帧、序列或标量的可调用函数。  
2.args, kwargs：tuple 和 dict，要传递给 func 的可选位置参数和关键字参数  
3.传递给 apply 的函数必须将 dataframe 作为其第一个参数并返回 dataframe、Series或 scalar。apply将负责将结果重新组合到一个数据帧或序列中.是一种高度灵活的分组方法  
4.缺点是使用它可能比使用 agg 或transform 等更具体的方法慢很多。  
```
df.groupby(by=['A']).agg({'C':[np.mean, 'sum'], 'D':['count',np.std]})
```  
