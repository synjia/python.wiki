Numpy array 条件替换
---
1. 使用python内置索引  
arr[arr > 255] = 255  
2. np.minimum(), np.maximum()和np.clip()  
对大于255的替换成255  
result = np.minimum(arr, 255)  
对小于0的替换成0  
result = np.maximum(arr, 0)  
如果不创建新的数组result, 只做in-place修改, 则使用参数out:  
np.minimum(arr, 255, out=arr)  
对于上限和/或下限  
result = np.clip(arr, 0, 255)  
同样有in-place  
np.clip(arr, 0, 255, arr)  
注意: in-place的修改要更慢一些  
3. np.where()  
对大于255的使用255替换  
np.where(nums > 255, 255, nums)  
该方法速度更快  
4. np.putmask()  
np.putmask(arr, arr > 255, 255)  

***
Numpy 运算
---
1.input_data=np.log(input_data)#log不带数字默认ln 参数有底数，数字或数组  
2.numpy.std(a, axis=None, dtype=None, out=None, ddof=0, keepdims=<no value>)  被除数是 len(data)-ddof  