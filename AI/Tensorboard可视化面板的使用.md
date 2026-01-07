# 小土堆pytorch学习



## 一、Tensorboard可视化面板的使用



### 1. 可视化面板命令行启动指令

`tensorboard --logdir=logs  (--port=xxxx [默认为6006]) `



### 2. 面板

#### 2.1标量面板

> writer.add_scalar(tag, value, step)   # 分别为标签，所要展示的值，步数

#### 2.2 图像面板

> writer.add_image(tag, value, step) ----->  这里注意value为numpy数组，需要转换格式，且最后的数据需要格式化，因为numpy默认为HWC格式， 通过指定dataformats='HWC'，告诉TensorBoard图像数据的排列方式，以便正确地读取和呈现图像

#### 2.3 日志

> `writer = SummaryWriter('logs')`	
>
> `logs`为要存储日志的文件夹名

#### 2.4 关闭面板

`writer.close()`  - - - > 记得要在最后进行关闭



### 3. 示例

```python
from torch.utils.tensorboard import SummaryWriter
from PIL import Image
import numpy as np
writer = SummaryWriter('logs')
image_path = "data/train/ants_image/6743948_2b8c096dda.jpg"
img_PIL = Image.open(image_path)
img_array = np.array(img_PIL)

writer.add_image("train", img_array, 2, dataformats='HWC')

# y = x
for i in range(100):
    writer.add_scalar('y=x', i, i)

writer.close()
```

_效果如下：_

<img src="C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20240612201634410.png" alt="image-20240612201634410"  />



**如下因为运行两次的标题都为test，且step第一次运行为1，第二次运行为2，故可以有如下效果**

writer.add_image("test", img_array, `1/2`, dataformats='HWC')



<img src="C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20240612201710053.png" alt="image-20240612201710053" style="zoom: 80%;" />





<img src="C:\Users\33828\AppData\Roaming\Typora\typora-user-images\image-20240612201734110.png" alt="image-20240612201734110" style="zoom:67%;" />



### 4. RGB图像的内存排列方式

> 4.1在计算机内存中，RGB图像的像素信息通常是按照BGR的顺序排列的，而不是RGB的顺序。这是因为在Windows平台上，像素数据是按照BGR的顺序存储在内存中的，而不是RGB的顺序。因此，当OpenCV读取一张RGB图像时，它会将像素数据按照BGR的顺序排列在内存中，而不是RGB的顺序。

> 4.2 在机器学习和[计算机视觉](https://so.csdn.net/so/search?q=计算机视觉&spm=1001.2101.3001.7020)领域中，常用的图像尺寸表示格式有HWC和CHW两种格式。其中，H、W、C分别表示图像的高度、宽度和通道数，或者通道数、高度和宽度。



## 二、一些技巧

### 1. 快捷方式辅助

- 可在`pycharm`内置控制台配合旁边的`structure`作为辅助调试工具

- `help(tool)` && `dir(tool)`作为学习工具

- <kbd>CTRL + P</kbd>查看一个函数所需参数 `or`  <kbd>ctrl + 点击链接</kbd>

	- 开启可视化面板基操：

		- ```
			writer = SummaryWriter("logs")
			
			writer.add_image("tensor_img", tensor_img)
			
			writer.close()
			```

### 2. \_\_call\_\_函数的使用

python中, 一个类，如果实现了__call__方法，那么这个类的实例就是callable对象（可调用对象）,__call__方法允许你像函数一样被调用, 这在程序设计上会带来非常大的便利性

#### 2.1 把对象伪装成函数

python中, 一个类，如果实现了__call__方法，那么这个类的实例就是callable对象（可调用对象），下面用一个示例来解释这段话

```python
class Stu:
    def __call__(self, name):
        print('你好' + name)

stu = Stu()
print(callable(stu))		# 返回bool类型的值代表是否有定义call方法
stu("三分梦")       # 像调用函数一样使用stu
```

程序输出结果

```python
True
你好三分梦
```

如果类Stu没有实现__call__方法，执行stu(), 则会报错

```text
TypeError: 'Stu' object is not callable
```





## 三、Transforms工具箱的使用





![image-20240613142516692](../../../Users/33828/AppData/Roaming/Typora/typora-user-images/image-20240613142516692.png)



