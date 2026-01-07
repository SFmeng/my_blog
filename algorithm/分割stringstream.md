`stringstream` 是 C++ 标准库中的一个类，用于将字符串作为流来处理。它可以方便地将字符串分割成多个部分（如单词），或者将不同类型的数据（如整数、浮点数、字符串）拼接成一个字符串。

以下是 Python 代码和 C++ 代码的对比：

#### Python 代码

```python
original = list(input().split())
original.reverse()
print(' '.join(original))
```

#### C++ 代码

```c++
#include <iostream>
#include <vector>
#include <sstream>
#include <algorithm>
using namespace std;

int main() {
    string input;
    getline(cin, input);

    vector<string> words;
    stringstream ss(input);
    string word;
    while (ss >> word) {
        words.push_back(word);
    }

    reverse(words.begin(), words.end());

    for (size_t i = 0; i < words.size(); i++) {
        if (i != 0) cout << " ";
        cout << words[i];
    }
    cout << endl;

    return 0;
}
```

### . **基本用法**

`stringstream` 的用法类似于 `cin` 和 `cout`，但它操作的是字符串而不是标准输入输出。

#### 头文件



```cpp
#include <sstream>
```

#### 创建对象



```cpp
stringstream ss;
```

#### 插入数据（类似 `cout`）



```cpp
ss << "Hello " << 123 << " " << 3.14;
```

#### 提取数据（类似 `cin`）



```c++
string word;
int number;
double pi;
ss >> word >> number >> pi;
```

### 2. **字符串分割**

`stringstream` 常用于将字符串按空格或其他分隔符分割成多个部分。

#### 示例：分割字符串

cpp

复制

```cpp
#include <iostream>
#include <sstream>
#include <vector>
using namespace std;

int main() {
    string input = "Hello World Here I Come";
    stringstream ss(input);  // 将字符串初始化为 stringstream
    vector<string> words;
    string word;

    // 使用 >> 操作符提取单词
    while (ss >> word) {
        words.push_back(word);
    }

    // 输出分割后的单词
    for (const auto& w : words) {
        cout << w << endl;
    }

    return 0;
}
```

#### 输出：

复制

```
Hello
World
Here
I
Come
```

------

### 3. **字符串拼接**

`stringstream` 可以将不同类型的数据拼接成一个字符串。

#### 示例：拼接字符串



```cpp
#include <iostream>
#include <sstream>
using namespace std;

int main() {
    stringstream ss;
    string name = "Alice";
    int age = 25;
    double height = 1.68;

    // 将数据插入 stringstream
    ss << "Name: " << name << ", Age: " << age << ", Height: " << height;

    // 获取拼接后的字符串
    string result = ss.str();
    cout << result << endl;

    return 0;
}
```

#### 输出：



```
Name: Alice, Age: 25, Height: 1.68
```

------

### 4. **类型转换**

`stringstream` 可以用于将字符串转换为其他类型（如整数、浮点数），或者将其他类型转换为字符串。

#### 示例：字符串转整数



```cpp
#include <iostream>
#include <sstream>
using namespace std;

int main() {
    string input = "12345";
    stringstream ss(input);
    int number;

    // 提取整数
    ss >> number;
    cout << "Number: " << number << endl;

    return 0;
}
```

#### 输出：



```cpp
Number: 12345
```

#### 示例：整数转字符串



```cpp
#include <iostream>
#include <sstream>
using namespace std;

int main() {
    int number = 12345;
    stringstream ss;

    // 将整数插入 stringstream
    ss << number;

    // 获取字符串
    string result = ss.str();
    cout << "String: " << result << endl;

    return 0;
}
```

#### 输出：



```cpp
String: 12345
```

------

### 5. **清空 `stringstream`**

如果需要重复使用 `stringstream` 对象，可以调用 `str("")` 清空内容，并调用 `clear()` 重置状态。

#### 示例：清空 `stringstream`



```cpp
#include <iostream>
#include <sstream>
using namespace std;

int main() {
    stringstream ss;
    ss << "Hello World";
    cout << "Before clear: " << ss.str() << endl;

    // 清空内容
    ss.str("");
    ss.clear();  // 重置状态

    ss << "New Content";
    cout << "After clear: " << ss.str() << endl;

    return 0;
}
```

#### 输出：



```cpp
Before clear: Hello World
After clear: New Content
```



### 模拟py中的split()

在 C++ 中，没有内置的 `split()` 函数，但可以通过以下方法模拟 Python 中的 `split()` 操作：

---

#### 方法 1：使用 `istringstream` 和 `vector`

这是最常用的方法，适用于按空格分割字符串。

```cpp
#include <iostream>
#include <sstream>
#include <vector>
#include <string>

vector<string> split(const string& str) {
    istringstream iss(str);  // 将字符串转换为输入流
    vector<string> tokens;
    string token;
    while (iss >> token) {  // 按空格分割
        tokens.push_back(token);
    }
    return tokens;
}

int main() {
    string input = "hello world this is C++";
    vector<string> result = split(input);
    for (const auto& word : result) {
        cout << word << endl;
    }
    return 0;
}
```

**输出**：
```
hello
world
this
is
C++
```

---

#### 方法 2：自定义分隔符

如果需要按特定字符（如逗号或分号）分割字符串，可以使用 `getline`。

```cpp
#include <iostream>
#include <sstream>
#include <vector>
#include <string>

vector<string> split(const string& str, char delimiter) {
    istringstream iss(str);
    vector<string> tokens;
    string token;
    while (getline(iss, token, delimiter)) {  // 按指定分隔符分割
        tokens.push_back(token);
    }
    return tokens;
}

int main() {
    string input = "apple,banana,orange,grape";
    vector<string> result = split(input, ',');
    for (const auto& word : result) {
        cout << word << endl;
    }
    return 0;
}
```

**输出**：
```
apple
banana
orange
grape
```

---

#### 方法 3：手动实现 `split()`

如果需要更灵活的分割逻辑，可以手动实现。

```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

vector<string> split(const string& str, const string& delimiter) {
    vector<string> tokens;
    size_t start = 0, end = str.find(delimiter);
    while (end != string::npos) {
        tokens.push_back(str.substr(start, end - start));  // 提取子串
        start = end + delimiter.length();  // 跳过分隔符
        end = str.find(delimiter, start);  // 查找下一个分隔符
    }
    tokens.push_back(str.substr(start));  // 添加最后一个子串
    return tokens;
}

int main() {
    string input = "hello::world::this::is::C++";
    vector<string> result = split(input, "::");
    for (const auto& word : result) {
        cout << word << endl;
    }
    return 0;
}
```

**输出**：
```
hello
world
this
is
C++
```


---

### 总结

| 方法               | 适用场景             | 优点                 | 缺点               |
| ------------------ | -------------------- | -------------------- | ------------------ |
| `istringstream`    | 按空格分割字符串     | 简单易用             | 只能按空格分割     |
| `getline`          | 按指定字符分割字符串 | 支持自定义分隔符     | 只能按单个字符分割 |
| 手动实现 `split()` | 按字符串分割字符串   | 灵活，支持任意分隔符 | 代码稍复杂         |

