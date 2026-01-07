==命令行常用命令==

```
(1) ctrl c: 取消命令，并且换行
(2) ctrl u: 清空本行命令
(3) tab键：可以补全命令和文件名，如果补全不了快速按两下tab键，可以显示备选选项
(4) ls: 列出当前目录下所有文件，蓝色的是文件夹，白色的是普通文件，绿色的是可执行文件
(5) pwd: 显示当前路径
(6) cd XXX: 进入XXX目录下, cd .. 返回上层目录
(7) cp XXX YYY: 将XXX文件复制成YYY，XXX和YYY可以是一个路径，比如../dir_c/a.txt，表示上层目录下的dir_c文件夹下的文件a.txt
(8) mkdir XXX: 创建目录XXX
(9) rm XXX: 删除普通文件;  rm XXX -r: 删除文件夹
(10) mv XXX YYY: 将XXX文件移动到YYY，和cp命令一样，XXX和YYY可以是一个路径；重命名也是用这个命令
(11) touch XXX: 创建一个文件
(12) cat XXX: 展示文件XXX中的内容
(13) 复制文本
 windows/Linux下：Ctrl + insert，Mac下：command + c
(14) 粘贴文本
 windows/Linux下：Shift + insert，Mac下：command + v 
```



# Linux常用命令

## 系统状况

**1**.``top``：查看所有进程的信息（Linux的任务管理器）

- 打开后，输入``M``：按使用内存排序
- 打开后，`输入P`：按使用CPU排序
- 打开后，输入``q``：退出

**2**.`df -h`：查看硬盘使用情况
**3**.`free -h`：查看内存使用情况
**4**.`du -sh`：查看当前目录占用的硬盘空间
**5**.`ps aux`：查看所有进程
**6**.`kill -9 pid`：杀死编号为``pid``的进程

	- 传递某个具体的信号：``kill -s SIGTERM pid``
7.`netstat -nt`：查看所有网络连接
8.`w`：列出当前登陆的用户
9.`ping www.baidu.com`：检查是否连网

## 文件权限

**1.**`chmod`：修改文件权限

- `chmod +x xxx`：给xxx添加可执行权限
- `chmod -x xxx`：去掉xxx的可执行权限
- `chmod 777 xxx`：将xxx的权限改成777
- `chmod 777 xxx -R`：递归修改整个文件夹的权限

## 文件检索

**1**.`find /path/to/directory/ -name '*.py'`：搜索某个文件路径下的所有*.py文件
**2.**`grep xxx`：从stdin中读入若干行数据，如果某行中包含``xxx``，则输出该行；否则忽略该行。
**3.**`wc`：统计行数、单词数、字节数

- 既可以从stdin中直接读入内容；也可以在命令行参数中传入文件名列表；
- `wc -l`：统计行数
- `wc -w`：统计单词数
- `wc -c`：统计字节数

**4**.`tree`：展示当前目录的文件结构

- `tree /path/to/directory/`：展示某个目录的文件结构
- `tree -a`：展示隐藏文件

**5**.`ag xxx`：搜索当前目录下的所有文件，检索xxx字符串
**6.**`cut`：分割一行内容

- 从stdin中读入多行数据
- `echo \$PATH | cut -d ':' -f 3,5`：输出PATH用:分割后第3、5列数据
- `echo \$PATH | cut -d ':' -f 3-5`：输出PATH用:分割后第3-5列数据
- `echo \$PATH | cut -c 3,5`：输出PATH的第3、5个字符
- `echo $PATH | cut -c 3-5`：输出PATH的第3-5个字符

**7.**`sort`：将每行内容按字典序排序

- 可以从stdin中读取多行数据
- 可以从命令行参数中读取文件名列表

**8**.`xargs`：将stdin中的数据用空格或回车分割成命令行参数

- ​	`find . -name '*.py' | xargs cat | wc -l`：统计当前目录下所有python文件的总行数

## 查看文件内容

**1**.`more`：浏览文件内容

​	回车：下一行
​	空格：下一页
​	`b`：上一页
​	`	q`：退出

**2**.`less`：与``more``类似，功能更全
	回车：下一行
	`	y`：上一行
	`	Page Down`：下一页
	`Page Up`：上一页
	`q`：退出
**3**.`head -3 xxx`：展示``xxx``的前3行内容
	同时支持从stdin读入内容
**4.**`tail -3 xxx`：展示``xxx``末尾3行内容
	同时支持从stdin读入内容

## 用户相关

`history`：展示当前用户的历史操作。内容存放在``~/.bash_history`中

## 工具

**1.**`md5sum`：计算``md5``哈希值
	可以从stdin读入内容
	也可以在命令行参数中传入文件名列表；
**2.**`time command`：统计``command``命令的执行时间
**3.**`ipython3`：交互式python3环境。可以当做计算器，或者批量管理文件。
``! echo "Hello World"``：!表示执行shell脚本
**4**.`watch -n 0.1 command`：每0.1秒执行一次`command`命令
**5**.`tar`：压缩文件
	``tar -zcvf xxx.tar.gz /path/to/file/*``：压缩

​	`tar -zxvf xxx.tar.gz`：解压缩

​	`tar -zxvf xxx.tar.gz -C yyy`：将`` xxx.tar.gz`` 解压到指定目录 `yyy `中

**6**.`diff xxx yyy`：查找文件``xxx``与``yyy``的不同点

