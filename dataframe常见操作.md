获取dataframe里重复的数据
---
```
#drop_duplicates(keep=False) 去重且不保留所有的重复数据
df=pd.concat([df.drop_duplicates(),df.drop_duplicates(keep=False)]).drop_duplicates(keep=False)
```