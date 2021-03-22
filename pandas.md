pandas
===

* `df.iloc[[2]]`是按照index的序值，`df.loc[[2]]`是按照index的具体值
  
* `df.iloc[1,list(df.columns).index('列名')]`，`df.loc[1,'列名']`选取具体哪行哪列  
 
* `orgin =  reviews_df.sort_values(["reviewerID","unixReviewTime"]).groupby("reviewerID",group_keys=False)` 排序分组  

* `pd.to_datetime()`生成的时间带分秒，`df['just_date'] = df['dates'].dt.date` 可去除分秒  

* 算分位数：  
  pandas 和 numpy中都有计算分位数的方法，pandas中是quantile，numpy中是percentile  
  `grouped=data.groupby(['id_1','id_2'])` #用quantile计算第40%的分位数 `grouped['gmv'].quantile(0.4)`  
  `np.percentile(a,0.4)`  

* pandas获取datetime类型列year    
  `kp30_left_hour_merge['year']=kp30_left_hour_merge['train_start_time'].dt.year`  

* 保留2位小时`.map(lambda x:(round(100*x))/100)`   

* python 判断变量不为None     `if x is not None`  

* `df.fillna(value={'列名'：值},inplace=True)`立即替换  

* 去重`df.drop_duplicates(inplace = True)`  

* 替换null/nan `jnc_merge.fillna(value={'ss':0,'holiday_ss':0},inplace=True)`  

* kmeans聚类单列数据 `np.array(jnc_merge['ss'],np.float).reshape(-1,1)`  

* Pandas dataframe 变list `df.values.tolist()`  
  a list 转化成array矩阵 `np.array(result).T`  
  b array转化成dataframe `pd.DataFrame(result)`  
  c 把Pandas中的dataframe转成numpy中的array 使用 `df=df.values`    

* `numpy.reshape(-1,1)` reshape(行数，列数) 如果其中一个为-1，Numpy会根据剩下的维度计算出数组的另外一个shape属性值  

* pandas多列apply : `df['Value'] = df.apply(lambda row: my_test(row['a'], row['c']), axis=1)`  

* Dataframe 保存本地csv `dt.to_csv('C:/Users/think/Desktop/Result.csv',columns=['name'])`  

* `print(temp_df.isnull().values.any())`#判断df是否有nan  
