## 													Cpp读入

在C++中，要读取一行一共有三种方法

 一.对于**字符数组：**
方法一：getline()
读入整行数据，它使用回车键输入的换行符来确定输入结尾。
调用方法: cin.getline(str, len);
第一个参数str是用来存储输入行的数组名称，第二个参数len是要读取的字符数。

```c++
 1 #include <iostream>
 2 using namespace std;
 3  
 4 int main()
 5 {
 6     char str[30];
 7     cin.getline(str, 30);
 8     cout << str << endl;
 9     return 0;
10 }
```


方法二：get()

调用方法：cin.get(str, len);

```c++
 1 #include <iostream>
 2 using namespace std;
 3  
 4 int main()
 5 {
 6     char str[30];
 7     cin.get(str, 30);
 8     cout << str << endl;
 9     return 0;
10 }
```

那么两者有何区别？
两者都读取一行输入，直至换行符。
然后，**getline将丢弃换行符，而get()将换行符保留在输入序列里。**

例如，假设我们连续两次调用get()：

cin.get(name, ArSize);

cin.get(dessert, ArSize);

由于第一个调用后，换行符将留在输入队列中，因此第二次调用时看到的第一个字符便是换行符。因此get()认为已到达行尾，而没有读取任何可读取的内容。如果不借助于帮助，get()将不能跨过该换行符。


所以，在使用cin.get()输入多行数据时，中间可以使用get()消除换行符。

```cpp
 1 #include <iostream>
 2 using namespace std;
 3  
 4 int main()
 5 {
 6     char str1[30], str2[30];
 7     cin.get(str1, 30);
 8     cin.get();//这样可以去掉换行符。
 9     cin.get(str2, 30);
10     cout << "str1: " << str1 << endl;
11     cout << "str2: " << str2 << endl;
12     return 0;
13 }
```

因为get(str, len)和get()都是cin的类成员，所以可以合并起来写：

```cpp
 1 #include <iostream>
 2 using namespace std;
 3  
 4 int main()
 5 {
 6     char str1[30], str2[30];
 7     cin.get(str1, 30).get();   // 注意这里！
 8     cin.get(str2, 30);
 9     cout << "str1: " << str1 << endl;
10     cout << "str2: " << str2 << endl;
11     return 0;
12 }
```

二.对于string类
**方法一:getline(cin, str)**

这说明这里的getline不是类方法。

在这里要注意的是：当 getline(cin, str);前面的输入是cin>>ss;的话，那么此处str的值时空的，因为他会读取上一行的结束符。

```cpp
 1 #include <iostream>
 2 #include <string>
 3 using namespace std;
 4  
 5 int main()
 6 {
 7     string str;
 8     getline(cin, str);
 9     cout << str << endl;
10     return 0;
11 }
```

