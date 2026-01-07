# 	Tensoflow



###  1.1 人工智能三学派



![image-20231207155340991](C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207155340991.png)





![image-20231207155629537](C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207155629537.png)



### 1.2 神经网络设计过程



![image-20231207155925853](C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207155925853.png)



- ==神经网络==：采集大量像是花萼的几个属性为==输入特征== ， 对应类别为==标签==，这两个数据对构成==数据集==

- 理性逻辑判断计算做出分类可以判断，不过随着数量的增加，一些专家往往能凭借直觉判断类别，这就是感性的神经网络

	

### 1.3张量生成



![image-20231207195253580](C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207195253580.png)



- **数据类型**

<img src="C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207195518742.png" alt="image-20231207195518742" style="zoom: 67%;" />

####  如何创建一个Tensor

​		<img src="C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207195852270.png" alt="image-20231207195852270" style="zoom:80%;" />



> 用几个逗号隔开则说明是几维张量，这里 shape=(2,)：两个元素（1，5）；一维张量

##### **如何将numpy的数据类型转换为Tensor数据类型**

<img src="C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207200242354.png" alt="image-20231207200242354" style="zoom:80%;" />

- /////////////////////////////////////////////////////////////////

	

- ![image-20231207200440790](C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207200440790.png)



> **维度：**
>
> ​	一维：直接写个数
>
> ​	二维 用 【行，列】
>
> ​	多维 用【n,m,j,k…….】



### 常用函数

> ​	1.强制tensor转换为该数据类型
>
> ​	**tf.cast**(张量名，dtype=数据类型)
>
>    2.计算张量维度上元素的最小值
>
> ​	**tf.reduce_min**(张量名)
>
> ​	3.计算张量维度上元素的最大值
>
> ​	**tf.reduce_max**（张量名）



- #####  理解axis

![image-20231207201835581](C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207201835581.png)



**eg:**

![image-20231207202218082](C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207202218082.png)



- #### tf.Variable

	![image-20231207202302997](C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207202302997.png)



- #### Tensorflow中的数学运算 

	1. 对应元素的四则运算：tf.add，tf.subtract，tf.multiply，tf.divide
	2. 平方、次方与开方：tf.square，tf.pow，tf.sqrt
	3. 矩阵乘：tf.matmul

​	==只有维度相同的张量才可以做四则运算==

​		  4.tf.GradientTape

<img src="C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207204602741.png" alt="image-20231207204602741" style="zoom: 50%;" />

 -  **enumerate** 

	*枚举*

​		enumerate是python的内建函数，它可遍历每个元素（如列表、元组或字符串），

​		组合为：索引  元素，常在for循环中使用。

​		enumerate(列表名)

​		<img src="C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207205000929.png" alt="image-20231207205000929" style="zoom: 33%;" />



- **tf.one_hot**

	<img src="C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207211419855.png" alt="image-20231207211419855" style="zoom:67%;" />

- **assign_sub**

​		赋值操作，更新参数的值并返回
​		调用assign_sub前，先用tf.Variable定义变量w为可训练（可自更新）

​		==w.assign_sub==(w要自减的内容)

​		<img src="C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207212045478.png" alt="image-20231207212045478" style="zoom:50%;" />

- **tf.argmax**

​		返回张量沿指定维度最大值的索引

​		tf.argmax(张量名，axis=操作轴)

<img src="C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20231207212735360.png" alt="image-20231207212735360" style="zoom:67%;" />



