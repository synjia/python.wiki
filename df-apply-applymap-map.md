dataframe
===

applymap
---
```
#applymap 会对dataframe每个单元格进行操作
df=df.applymap(lambda x:"%.2f" % x)#小数保留2位小数
```

apply
---
`DataFrame.apply(func, axis=0, raw=False, result_type=None, args=(), **kwds)`
1.当axis=0时，对每列columns执行指定函数；当axis=1时，对每行row执行指定函数。
2.无论axis=0还是axis=1，其传入指定函数的默认形式均为Series，可以通过设置raw=True传入numpy数组。
3.对每个Series执行结果后，会将结果整合在一起返回（若想有返回值，定义函数时需要return相应的值）
```

```

series
===

apply
---
```
```

map
---
```

```
