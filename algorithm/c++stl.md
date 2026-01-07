###    c++/stl

vector,变长数组,倍增的思想
            //一旦溢出 就重新申请一倍的空间 并且copy一遍原数组
            //存储10 6 次方 1+2+4+8..+5*10 5=10 6次方均摊下来是O(1) 
    //vector<int>a; 
    //i<a.size a[i] 
    //auto i=a.begin() i!=a.end cout<<*i<<endl;
        vector<int>::iterator i=a.begin() i!=a.end cout<<*i<<endl;
        for(auto x:a) cout<<x<<' '; 更快

    size()返回元素个数
    empty()返回是否为空
    clear(清空
    front()/back()
    push_back()/pop_back()
    begin()/end()
    []
    支持比较运算,按字典序
    //字典序 a(4,3),b(3,4) a<b


pair<int, int> //二元组 可以嵌套 是预定好的结构体 比较方便
    first,第一个元素
    second,第二个元素
    支持比较运算,以first为第一关键字,以second为第二关键字（字典序)
    // 构造方式 p=make_pair(10,yxc);
    // p={20,"abc"}; 按属性来排序 

string 字符串,substr(起始位置,长度(超出 则停止为止)), c_str()
    size()/length() 返回字符串长度
    empty()
    clear()
    a+='c'/"abc";
    printf("%s\n",a.c_str)(返回a的起始地址)

queue 队列
    size()
    empty()
    push()向队尾插入一个元素
    front()返回队头元素
    back()返回队尾元素
    pop(）弹出队头元素
    //清空 q=queue<int>();

priority_queue,优先队列,默认是大根堆
    push() // 实现小根堆 heap(-x);
    // priority_queue<int,vector<int>,greater<int>> heap;
    top() 返回堆顶元素
    pop() 弹出堆顶元素

stack,栈
    size()
    empty()
    push()向栈顶插入一个元素
    top()返回栈顶元素
    pop() 弹出栈顶元素

deque,双端队列 //比其他数据类型低了好多
    size()
    empty()
    clear()
    front()/back()
    push_back()/pop_back( )
    push_front()/pop_front()
    begin() / end ()
    []

set,map,multiset, multimap,基于平衡二叉树（红黑树）,动态维护有序序列
    size()
    empty()clear()
    begin()/end()  ++,--返回前驱和后继 时间复杂度 O(logN)
    set/multiset //后者可以重复元素
        insert()插入一个数 
        find()查找一个数 没有就返回end迭代器
        count()返回某一个数的个数
        erase()
            (1)输入是一个数x,删除所有x(k + logn)
            (2)输入一个迭代器,删除这个迭代器
    lower_bound ( )/ upper_bound()
        lower_bound(x)―返回大于等于x的最小的数的迭代器
        upper_bound(x)返回大于x的最小的数的迭代器
    map/multimap
        insert()插入的数是一个pair
        erase()输入的参数是pair或者迭代器
        find()
    [] //像数组一样来用它 map<string,int> a; a["yxc"]=1; n(logN)

unordered_set,unordered_map,unordered_multiset,unordered_multimap,哈希表
    和上面类似,增删改查的时间复杂度是o(1)
    不支持lower_bound( )/ upper_bound(),迭代器的++,--

bitset,压位
    bitset<10000> s;//个数 
    //只希望知道某个为止上是1 0
    // 1024 bool(1字节) 1024B=1kB 使用bitset 用01 记录bool 此时只需要128B就可以了 省8倍内存
    // 主要就是省空间
    ~,&,|,^ //取反 与 或 亦或
    >>,<< //移位操作
    ==,!=
    []   //取出来某位是0是1

    count()返回有多少个1 
    any()判断是否至少有一个1 s全0 false
    none()判断是否全为0 这个True
    set()把所有位置成1
    set(k, v)将第k位变成v
    reset()把所有位变成0
    flip()等价于～
    flip(k)把第k位取反


