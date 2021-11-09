模式匹配
---
```
from pampy import match, _
def f1():
    return 2
def f2():
    return 4
def f3():
    return 8
def f4():
    return 7
def get_pet(n):
    return match(n,
                 1, f1(),
                 2, f2(),
                 3, f3(),
                 _, f4())

for i in range(0, 10):
    print(get_pet(i))
```

模式匹配用于dataframe
---
```
import pandas as pd
from pampy import match, _
dict_a = {'ID': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 'English': [78, 68, 59, 68, 58, 97, 97, 67, 78, 99],'Math': [89, 86, 98, 96, 87, 87, 87, 98, 76, 99],
          'Chinese': [95, 79, 78, 86, 68, 89, 76, 97, 96, 98], 'ClassId': [2, 2, 1, 3, 3, 1, 1, 2, 1, 3],
          'name':['小一','小二','小三','小四','小五','小六','','小一','小二','小二']}

dff = pd.DataFrame.from_dict(dict_a)
def test(df, a):
    test3 = df['English']
    print('test3', test3,'Math',df['name'],type(df['name']))
    # print(df)
    df['test1'] = df['English'] + a
    df['test2'] = df['Math'] - a
    df['name']=match(df['name'],
                      '小一',1,
                      '小二',2,
                      '',0,
                      _,-1)
    return df
dffff=dff.apply(test,a=10, axis=1)
dffff['ne']=dffff.index+1
print(dffff)
```