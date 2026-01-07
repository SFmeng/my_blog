# leetcode125.验证回文串

[125. 验证回文串 - 力扣（LeetCode）](https://leetcode.cn/problems/valid-palindrome/description/)

[c++内置函数实现字符串翻转（reverse，strrev，string 构造函数）_c++ 字符串 翻转 内置函数_猿六凯的博客-CSDN博客](https://blog.csdn.net/u014339447/article/details/109232871)



#### 题目：

> 如果在将所有大写字符转换为小写字符、并移除所有非字母数字字符之后，短语正着读和反着读都一样。则可以认为该短语是一个 **回文串** 。
>
> 字母和数字都属于字母数字字符。
>
> 给你一个字符串 `s`，如果它是 **回文串** ，返回 `true` ；否则，返回 `false` 。

------





```c++

class Solution {

public:

  bool isPalindrome(string s) {

  string sgood;

  for(char ch : s)

  {

​    if(isalnum(ch)){

​      sgood += tolower(ch);

​    }

  }

  //翻转然后判断是否相等

  // strrev(sgood);  //算法题一般不能使用，因为不包含cstring



  // 1.利用string构造函数（string）

  string sgood_rev(sgood.rbegin(),sgood.rend());

  return sgood == sgood_rev;



  //2.利用algorithm中函数reverse

  // string beg = sgood;

  // reverse(sgood.begin(),sgood.end());

  // return sgood == beg;

  }

};
```





##### c++内置函数实现字符串翻转（reverse，strrev，string 构造函数）

> 在写程序的时候，我们经常需要将字符串进行翻转。c++中内置的函数有不少个可以实现该功能。
> 1.strrev函数。（cstring）
>
> ```c++
> #include <iostream>
> #include <cstring>
> using namespace std;
> 
> int main()
> {
>     string s="abcd";
> strrev(s);
>  
> cout<<s<<endl;
>  
> return 0;
> ```
> }
>
> 一般算法题中不能使用，因为不包含cstring。
>
> 2.reverse函数（algorithm）
>
> ```c++
> #include <iostream>
> #include <string>
> #include <algorithm>
> using namespace std;
> 
> int main()
> {
>     string s = "abcd";
> reverse(s.begin(),s.end());
>  
> cout<<s<<endl;
>  
> return 0;
> ```
> }
> 一般算法题中基本能用，偶尔不能用。因为有些题解不让使用algorithm。空间消耗小。
>
> 3.利用string构造函数（string）
>
> #include <iostream>
> #include <string>
> #include <algorithm>
> using namespace std;
> int main() {
> 	string s = "hello";
>     cout<<string(s.rbegin(),s.rend())<<endl;//通过string构造函数，传入原字符串的逆向迭代器。
>     return 0;
>  }