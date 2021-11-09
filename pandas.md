pandas
===

df索引定位 改列名
---
* `df.iloc[[2]]`是按照index的序值，`df.loc[[2]]`是按照index的具体行索引值，若df第一行行索引是1，则`df.iloc[[0]]`与`df.loc[[1]]`相同
  
* `df.iloc[1,list(df.columns).index('列名')]`，`df.loc[1,'列名']`选取具体哪行哪列  

* 重命名rename: `df= df.rename(index={前:后}，columns={前:后})` 须返回df  

* `df=df.reset_index(drop=True)`#重置索引并删除原索引 聚合函数后`df.reset_index()`即可去除复合索引  


df计算
---
* 算分位数：  
  pandas 和 numpy中都有计算分位数的方法，pandas中是quantile，numpy中是percentile  
  `grouped=data.groupby(['id_1','id_2'])` #用quantile计算第40%的分位数 `grouped['gmv'].quantile(0.4)`  
  `np.percentile(a,0.4)`  

* pandas获取datetime类型列year    
  `kp30_left_hour_merge['year']=kp30_left_hour_merge['train_start_time'].dt.year`  

* 保留2位小时`.map(lambda x:(round(100*x))/100)`   

* `pd.to_datetime()`生成的时间带分秒，`df['just_date'] = df['dates'].dt.date` 可去除分秒  

* kmeans聚类单列数据 `np.array(jnc_merge['ss'],np.float).reshape(-1,1)`  

* pandas多列apply : `df['Value'] = df.apply(lambda row: my_test(row['a'], row['c']), axis=1)`  

df分组，聚合，排序
---
 
* 对一列聚合`df_agg=df.groupby(['od','res_class','seat_type_code'],as_index=False)['result'].agg(['mean','median'])`  

* `orgin =  reviews_df.sort_values(["reviewerID","unixReviewTime"]).groupby("reviewerID",group_keys=False)` 排序分组  
  
df list 变形
---

* Pandas列 返回list `df['A'].unique()` 或者`df['A'].tolist()`  

* Pandas dataframe 变list `df.values.tolist()`  
  a list 转化成array矩阵 `np.array(result).T`  
  b array转化成dataframe `pd.DataFrame(result)`  
  c 把Pandas中的dataframe转成numpy中的array 使用 `df=df.values`    

* `numpy.reshape(-1,1)` reshape(行数，列数) 如果其中一个为-1，Numpy会根据剩下的维度计算出数组的另外一个shape属性值  
  
df 读写
---
* Dataframe 保存本地csv 
`dt.to_csv('C:/Users/think/Desktop/Result.csv',columns=['name'])`  
* Dataframe 读写本地excel 
```
#sheet_name=None 读取多页excel 返回k=表名v=df字典; sheet_name=0 读取默认第一页excel 返回df
import os
df_all=pd.DataFrame()#空dataframe
for i in os.listdir(r'D:\20210506\87\pycharmwork\SimpleDash\zhongdian\origin_data\data'):#读取文件夹下所有excel文件
    one_df = pd.read_excel(r'D:\20210506\87\pycharmwork\SimpleDash\zhongdian\origin_data\data\{}'.format(i),sheet_name=None)
    for k,v in one_df.items():
        v['商户编码']=i.split('.')[0] if i.split('.')[0] else 'error'
        v['品牌']=k.split('=')[0] if k.split('=') else 'error'
        v['子类']=category_dict[k.split('=')[1] if k.split('=') else 'error']
        v['表名']=k
        df_all=pd.concat([df_all,v],axis=0)
df_all=df_all.drop_duplicates().reset_index(drop=True)#重置索引删除原索引
columns=['大系列','品牌','配置','商户编码','小系列型号','型号','表名','小系列','子类','含税','未税']
df_all=df_all[columns]#按指定顺序返回指定列
df_all.to_excel(r'D:\20210506\87\pycharmwork\SimpleDash\zhongdian\origin_data\ZJ_all.xlsx',index=False,header=True)#index=False 写入excel不存索引列
```

*  连接pg数据库
```
from sqlalchemy import create_engine
pgengine=create_engine('postgresql+psycopg2://user:password@198.218.x.x/ttrms_db')
pg_query="selecto,d,inflection_points from inflection_point where year=2019;"
pg_df=pd.read_sql_query(pg_query,pgengine)
```
*  连接gbase/MySQL/oceanbase数据库  
```
from sqlalchemy import create_engine
engine=create_engine('mysql+pymysql://user:password@198.218.x.x:5258/rmdssdb?charset=utf8')
df_od=pd.read_sql_query(sql_od,engine)
df_od.to_sql(table_name, engine, if_exists=if_exists, index=False, chunksize=100)

import pymysql
def save_origin_data(df, table_name):
    db = pymysql.connect(host='xxx', port=2883, user='root', password='xxx',database='dev')
    cursor = db.cursor()
    batch_no = df['ddmp_batch_no'].values.tolist()[0]
    del_str = """ delete from {} where DDMP_BATCH_NO in ('{}')""".format(table_name, batch_no)
    cursor.execute(del_str)#删除
    db.commit()
    key_sql = ','.join(df.keys())
    values = df.values.tolist()
    value_sql = ','.join(['%s'] * df.shape[1])
    insert_data_str = """ insert into %s (%s) values (%s)""" % (table_name, key_sql, value_sql)#单纯插入多行
    update_insert_data_str=""" insert into %s (%s) values (%s) ON DUPLICATE KEY UPDATE""" % (table_name, key_sql, value_sql)
    update_str = ','.join([" {key} = VALUES({key})".format(key=key) for key in keys])
    update_insert_data_str += update_str#存在则更新无则新增
    cursor.executemany(insert_data_str, values)
    db.commit()
    cursor.close()
    db.close()

def get_origin_data(table_name, batch_no):
    db = pymysql.connect(host='xxx', port=2883, user='root', password='xxx',database='dev')
    cursor = db.cursor()
    cursor.execute('''select * from {} where ddmp_batch_no in ('{}')'''.format(table_name, batch_no))  
    data = cursor.fetchall()#条件查询返回df
    columns = [col[0] for col in cursor.description]
    df = pd.DataFrame(list(data), columns=columns)
    cols = ['big_series', 'config', 'small_series', 'model', 'model_part', 'untaxed', 'tax_inclusive',
            'merchant_code', 'brand', 'subclass', 'sheet_name', 'ddmp_batch_no']
    db.close()
    return df[cols]

```
*  连接sqlserver数据库  
```
from sqlalchemy import create_engine
engine = create_engine('mssql+pymssql://xxx:xxx@xxx:1433/xxx', echo=False)
sql_query = "select subtitle,stdvalue,primitive,simplevalue from dbo.ShuJuZiDian_Cfg where subtitle='CPU型号'"
df=pd.read_sql_query(sql_query, engine)
```

df去重
---
* 使用pandas自带的dropna()方法：  
  删除表中某行全部为NaN的行 `nonan_df = df.dropna(axis=0, how='all')`  
  删除表中某行含有任何NaN的行 `nonan_df = df.dropna(axis=0, how='any')`  

* 使用pandas自带的drop_duplicates方法：  
  去掉UNIT_ID和KPI_ID列中重复的行，并保留重复出现的行中第一次出现的行   
  `norepeat_df = df.drop_duplicates(subset=['A_ID', 'B_ID'], keep='first') `     
  当keep=False时，就是去掉所有的重复行    
  当keep=‘first’时，就是保留第一次出现的重复行   
  当keep=’last’时就是保留最后一次出现的重复行。   
  （注意，这里的参数是字符串，要加引号！！！） 

* 立即去重`df.drop_duplicates(inplace = True)`  
 
na,null处理 判断
---
* `df.fillna(value={'列名'：值},inplace=True)`立即替换  

* 替换null/nan `jnc_merge.fillna(value={'ss':0,'holiday_ss':0},inplace=True)`  

* `print(temp_df.isnull().values.any())`#判断df是否有nan

* python 判断变量不为None     `if x is not None`  

* `df=df.replace([np.inf,-np.inf],-2)`  替换正负无限大为某值  

* isalnum()必须是数字和字母的混合，字符串有空格也是返回False  
  isalpha()不区分大小写  全是字母返回True  
  isdigit()字符串全是数字返回True  




