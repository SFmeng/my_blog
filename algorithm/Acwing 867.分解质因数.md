### Acwing 867.分解质因数

[分解质因数](https://www.acwing.com/problem/content/description/869/)

------

![image-20230915185944238](C:/Users/33828/AppData/Roaming/Typora/typora-user-images/image-20230915185944238.png)

------



**这里有个性质：n中最多只含有一个大于sqrt(n)的质因子。**

![image-20230915194638260](C:/Users/33828/AppData/Roaming/Typora/typora-user-images/image-20230915194638260.png)

------

```c++
#include<iostream>
using namespace std;

void decompose(int x)
{
    for(int i = 2; i <= x / i; i++)
    {
        if(x % i == 0)
        {
            int s = 0;
            while(x % i == 0)
            {
                x /= i;
                s++;
            }
            cout << i << " " << s << endl;
        }
    }
    if(x > 1) cout << x << " " << 1 << endl;    //最多只有一个大于根下n的质因子（两个相乘就大于n了）
    cout << endl;
}

int main()
{
    int n;
    cin >> n;
    while(n--) 
    {
        int x;
        cin >> x;
        
        decompose(x);
        
    }
    
    
    return 0;
}
```

