## 1. 精度decimal

- 在计算总和时，浮点数的累加可能会导致精度丢失，尤其是在数据量较大时。

- 需要使用更高精度的浮点数库（如 decimal 模块）来避免精度问题。

```python
from decimal import Decimal, getcontext

# 设置浮点数精度
getcontext().prec = 20

# 输入处理
n = int(input())
a = list(map(Decimal, input().split()))

# 初始化
total = Decimal(0)

# 格式化输出
print("{:.2f}".format(float(total)))  # 保留两位小数
```

## 2. 分数fractions

- 多个高精度间进行运算，可能会导致精度损失等问题，可以采用分数运算

```python
from fractions import Fraction

a = Fraction(2, 7)
print(a)	# 2/7
b = Fraction(3, 7)
print(b)	# 3/7
print(a + b)	# 5/7
print(a / 2)	# 1/7
```

## 3. 字典

```
d.pop(key)  #返回 key 对应的 value 值，并在字典中删除这个键值对
d.get(key,default_value = None) #获取 key 对应的值，如果不存在返回 default_value
d.keys()    #键构成的可迭代对象
d.values()  #值构成的可迭代对象
d.items()   #键值对构成的可迭代对象
d = defaultdict(list)   # 指定了具有默认值空列表的字典
d[key] = value

dic = {chr(i) : i - ord('a') + 1 for i in range(ord('a'), ord('z') + 1)}
```


---

###  `OrderedDict`

`OrderedDict` 是一个有序的字典类型，

*   **有序**：`OrderedDict` 中的键值对有特定的顺序，遍历时的顺序保持不变。

```python
from collections import OrderedDict
d = OrderedDict([('a', 1), ('b', 2), ('c', 3)])
print(d)  # 输出：OrderedDict([('a', 1), ('b', 2), ('c', 3)])
```

------

## 3、`index()`方法详解

#### 1. **基本作用**

`index()`用于返回指定元素在列表中首次出现的索引位置。若元素不存在会抛出`ValueError`，因此常配合`count()`或`in`使用

**语法**：

```python
list.index(element, start, end)
```

#### 2. **参数说明**

- **element**：要查找的元素值
- **start**（可选）：搜索起始索引，默认0
- **end**（可选）：搜索结束索引（不包含），默认列表末尾

**示例**：

```python
fruits = ["apple", "banana", "cherry", "banana"]
print(fruits.index("banana"))        # 输出1[6](@ref)
print(fruits.index("banana", 2))     # 输出3（从索引2开始查找）[6](@ref)
```



## 4. 二分 bisect

**bisect 模块的函数**

`bisect` 模块提供了两个主要函数：

1. `bisect_left(a, x, lo=0, hi=len(a))`：在列表 `a` 中查找元素 `x` 的插入点，保证 `a` 在插入 `x` 之后仍然有序。返回 `x` 应该插入的索引。如果 `x` 已经存在于列表中，返回 `x` 的索引。
2. `bisect_right(a, x, lo=0, hi=len(a))`：与 `bisect_left` 类似，但是如果 `x` 已经存在于列表中，返回 `x` 的索引 + 1。

![image-20250321070508212](../../../Users/33828/Desktop/科研/背影识别/image-20250321070508212.png)

![image-20250321070629045](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250321070629045.png)

![image-20250321070845507](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250321070845507.png)

## 6. 用round()来保留存储n位小数

你可以使用 Python 的 `round()` 函数来保留一个小数的后一位。以下是示例代码：

```python
num = 12.3456
result = round(num, 1)
print(result)  # 输出：12.3
```

在上面的代码中，`round()` 函数的第二个参数是保留的小数位数。在本例中，我们将其设置为 1，以保留一位小数。

如果你想将小数四舍五入到最接近的整数，可以使用 `round()` 函数而不指定第二个参数：

```python
num = 12.7
result = round(num)
print(result)  # 输出：13
```

如果你想截断小数（即简单地删除小数部分），可以使用 `math.floor()` 或 `math.ceil()` 函数：

```python
import math

num = 12.7
result = math.floor(num)
print(result)  # 输出：12

num = 12.7
result = math.ceil(num)
print(result)  # 输出：13
```

或者，你也可以使用 `int()` 函数来截断小数：

```python
num = 12.7
result = int(num)
print(result)  # 输出：12
```

请注意，使用 `int()` 函数会截断小数，而不是四舍五入。



## 7. 鱼与熊掌 – （&交集 + defaultdict(list)）


给定 *n* 个人对 *m* 种物品的拥有关系。对其中任意一对物品种类（例如“鱼与熊掌”），请你统计有多少人能够兼得？

### 输入格式：

输入首先在第一行给出 2 个正整数，分别是：*n*（≤105）为总人数（所有人从 1 到 *n* 编号）、*m*（2≤*m*≤105）为物品种类的总数（所有物品种类从 1 到 *m* 编号）。
随后 *n* 行，第 *i* 行（1≤*i*≤*n*）给出编号为 *i* 的人所拥有的物品种类清单，格式为：

```
K M[1] M[2] ... M[K]
```

其中 `K`（≤103）是该人拥有的物品种类数量，后面的 `M[*]` 是物品种类的编号。题目保证每个人的物品种类清单中都没有重复给出的种类。
最后是查询信息：首先在一行中给出查询总量 *Q*（≤100），随后 *Q* 行，每行给出一对物品种类编号，其间以空格分隔。题目保证物品种类编号都是合法存在的。

### 输出格式：

对每一次查询，在一行中输出两种物品兼得的人数。

### python解题代码

```python
import sys
from collections import defaultdict

N = 100010

def main():
    n, m = map(int, sys.stdin.readline().split())
    v = defaultdict(list)

    for i in range(1, n + 1):
        x_list = map(int, sys.stdin.readline().split())[1:]
        for x in x_list:
            v[x].append(i)

    q = int(sys.stdin.readline())
    for _ in range(q):
        x, y = map(int, sys.stdin.readline().split())
        ans = list(set(v[x]) & set(v[y]))
        print(len(ans))

if __name__ == "__main__":
    main()
    
```



## 9. python语法



![image-20250329001018420](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250329001018420.png)

![image-20250329001054832](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250329001054832.png)



## 10. python算法入门基础

### 10.1 快读模板

```python
import sys
input = lambda : sys.stdin.readline().strip()
```



### 10.2 读到文件末尾

```python
import sys

for line in sys.stdin:
    line = line.strip()
```



### 10.3 字符串 API

- s1.startswith(s2, beg = 0, end = len(s2))

用于检查字符串 s1 是否以字符串 s2 开头。是则返回 True。如果指定 beg 和 end，则在 s1 [beg: end] 范围内查找。

- 使用 ascii_lowercase 遍历 26 个字母。
- 使用 ascii_lowercase 遍历26个字母

## 11. 日期

![image-20250322122817546](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250322122817546.png)



![image-20250322122049874](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250322122049874.png)

![image-20250329002720513](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250329002720513.png)

## 12. 数论

![image-20250322122102632](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250322122102632.png)

## 13. 并查集与堆

![image-20250324004209017](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250324004209017.png)



![image-20250323191028153](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250323191028153.png)

![image-20250323191112505](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250323191112505.png)

![image-20250323191205988](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250323191205988.png)

![image-20250323191421731](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250323191421731.png)

![image-20250323191529349](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250323191529349.png)





## 14. 图论

### 邻接矩阵

![image-20250324004032998](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250324004032998.png)

### 邻接表

![image-20250324004511795](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250324004511795.png)

![image-20250324004820539](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250324004820539.png)

### Floyd

![image-20250329002245947](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250329002245947.png)

```python
for _ in range(m):
    u, v, w = map(int, input().split())
    g[u][v] = g[v][u] = w

for k in range(n):
    for u in range(n):
        for v in range(n):
            g[u][v] = min(g[u][v], g[u][k] + g[k][v])
```



### Dijkstra

```python
from math import inf
n, m = map(int, input().split())
g = [[inf] * n for _ in range(n)]
for _ in range(m):
    u, v, w = map(int, input().split())
    g[u][v] = g[v][u] = w
    g[u][u] = g[v][v] = 0


d = [inf] * n
d[4] = 0
s = set() # S集合为已经确定的节点集合

for _ in range(n - 1):
    x = -1
    # 从 U - S中找出距离S最近的节点
    for u in range(n):
        if u not in s and (x < 0 or d[u] < d[x]):
            x = u
    s.add(x)

    # 松弛，对每个节点判断以x作为中间节点时，是否距离原点更加
    for u in range(n):
        d[u] = min(d[u], d[x] + g[u][x])

print(d) # [10, 11, 16, 7, 0]
```





## 15. 前缀和与离散化

### 1. 一维前缀

```
p = 0 * [n + 1]
for i in range(n):
    p[i + 1] = p[i] + a[i]
```



### 2. 离散化

![image-20250329002435770](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20250329002435770.png)



### 3. 差分

```python
N = 10 ** 5 + 10
n, m = map(int, input().split())
a = [0] + list(map(int, input().split()))
b = [0] * N
def insert(l, r, c):
    b[l] += c
    b[r + 1] -= c

for i in range(1, n + 1): insert(i, i, a[i])
for _ in range(m):
    l, r, c = map(int, input().split())
    insert(l, r, c)

for i in range(1, n + 1): b[i] += b[i - 1]
for i in range(1, n + 1): print(b[i], end=' ')
```

### 16. 搜索迭代最大限度

```python
import sys
sys.setrecursionlimit(100000)	# 系统默认为1000
```

