python求多个区间数组交集
---
interval对象初始化参数（lower_bound=-Inf, upper_bound=Inf, **kwargs）三个boolean参数closed,lower_closed,upper_closed分表表示全闭，左闭右开，左开右闭。  
比如：  
r = Interval(upper_bound=62, closed=False)  
between(a, b, closed=True)：返回以a和b为界的区间  
less_than(a)：小于a的所有值构成interval，类似的还有less_than_or_equal_to，greater_than，greater_than_or_equal_to函数  
join(other)：将两个连续的intervals组合起来  
overlaps(other)：两个区间是否有重叠  
adjacent_to(other)：两个区间是否不重叠的毗邻  