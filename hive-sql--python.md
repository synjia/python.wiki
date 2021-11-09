分组排序
---
```
select *,row_number() over (partition by class_id order by math,english,chinese) from jnc_test ;

import pandas as pd
dict_a = {'ID': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 'English': [78, 68, 59, 68, 58, 97, 97, 67, 78, 99],'Math': [89, 86, 98, 96, 87, 87, 87, 98, 76, 99],
          'Chinese': [95, 79, 78, 86, 68, 89, 76, 97, 96, 98], 'ClassId': [2, 2, 1, 3, 3, 1, 1, 2, 1, 3]}
dff = pd.DataFrame.from_dict(dict_a)
def sort_3(df):
    return df.sort_values(by=['English', 'Math', 'Chinese'], ascending=[False, False, False])
dfff = dff.groupby(['ClassId'], as_index=False).apply(sort_3)#多列

```

row_number,lag,lead
---
```
df = pd.DataFrame({'A': [12, 20, 12, 5, 18, 11, 18], 'C': ['A', 'B', 'A', 'B', 'B', 'A', 'A']})
df['row_number'] = df['A'].groupby(df['C']).rank(ascending=True, method='max')
df['lag'] = df.sort_values('A').groupby('C')['A'].shift(1)  # 必须先排序
df['lag'] = df.sort_values('A').groupby('C')['A'].shift(-1)
```