# C++面向对象程序设计

# 2019~2020 学年第二学期期末考试试卷

----------------------------------------------

## 一、选择题

### 1. 以下哪个不是C++语言的关键字______。
- [ ] A. `statics`
- [ ] B. `inline`
- [ ] C. `cout`
- [ ] D. `struct`

> **答案**：A（C）  
> **解析**：`statics` 不是 C++ 关键字（正确拼写应为 `static`），`cout` 是标准库对象而非关键字。

<br>

#### C++ keywords
| A - C                  | D - P                     | R - Z                     |
|------------------------|---------------------------|---------------------------|
| `alignas` (C++11)      | `decltype` (C++11) (2)     | `reflexpr` (reflection TS) |
| `alignof` (C++11)      | `default` (1)              | `register` (3)            |
| `and`                  | `delete` (1)               | `reinterpret_cast`        |
| `and_eq`               | `do`                      | `requires` (C++20)        |
| `asm`                  | `double`                  | `return`                  |
| `atomic_cancel` (TM TS)| `dynamic_cast`            | `short`                   |
| `atomic_commit` (TM TS)| `else`                    | `signed`                  |
| `atomic_noexcept` (TM TS)| `enum` (1)              | `sizeof` (1)              |
| `auto` (1) (3) (4) (5) | `explicit`                | `static`                  |
| `bitand`               | `export` (1) (4)          | `static_assert` (C++11)   |
| `bitor`                | `extern` (1)              | `static_cast`             |
| `bool`                 | `false`                   | `struct` (1)              |
| `break`                | `float`                   | `switch`                  |
| `case`                 | `for` (1)                 | `synchronized` (TM TS)    |
| `catch`                | `friend`                  | `template`                |
| `char`                 | `goto`                    | `this` (5)                |
| `char8_t` (C++20)      | `if` (3) (5)              | `thread_local` (C++11)    |
| `char16_t` (C++11)     | `inline` (1) (3)          | `throw` (3) (4)           |
| `char32_t` (C++11)     | `int` (1)                 | `true`                    |
| `class` (1)            | `long`                    | `try`                     |
| `compl`                | `mutable` (1)             | `typedef`                 |
| `concept` (C++20)      | `namespace`               | `typedid`                 |
| `const`                | `new`                     | `typename` (3) (4)        |
| `consteval` (C++20) (5)| `noexcept` (C++11)        | `union`                   |
| `constexpr` (C++11) (3)| `not`                     | `unsigned`                |
| `constraint` (C++20)   | `not_eq`                  | `using` (1) (4)           |
| `const_cast`           | `nullptr` (C++11)         | `virtual`                 |
| `continue`             | `operator` (1)            | `void`                    |
| `contract_assert` (C++26)| `or`                     | `volatile`                |
| `co_await` (C++20)     | `or_eq`                   | `wchar_t`                 |
| `co_return` (C++20)    | `private` (4)             | `while`                   |
| `co_yield` (C++20)     | `protected`               | `xor`                     |
|                        | `public`                  | `xor_eq`                  |

### 2. 类Demo的复制构造函数的原型是______。
- [ ] A. `Demo& Demo(Demo& rhs)`
- [ ] B. `Demo(Demo& rhs)`
- [ ] C. `Demo& Demo(const Demo& rhs)`
- [ ] D. `Demo(const Demo& rhs)`

> **答案**：D  
> **解析**：复制构造函数的正确形式为 `Demo(const Demo&)`，需接受常量引用且无返回类型。

<br>

#### Nice类

如果一个类定义了如下的函数，则称为Nice类：  
|                  |                      |        |
|------------------|----------------------|--------|
| 缺省构造函数      | default constructor  | `T();` |
| 复制构造函数      | copy constructor     | `T(const T& t);` |
| 复制赋值运算符    | copy assign operator | `T& operator=(const T& t);` |
| 移动构造函数      | move constructor     | `T(T&& t);` |
| 移动赋值运算符    | move assign operator | `T& operator=(T&& t);` |
| 析构函数          | destructor           | `~T();` |
| 相等比较运算符    | equal relationship operator | `bool operator==(const T& t1, const T& t2);` <br> `bool operator!=(const T& t1, const T& t2);` |

### 3. 以下定义有效的是______。
1. `const std::string hello = "Hello";`  
   `const std::string message = hello + ", world" + "!";`  
2. `const std::string world = ", world";`  
   `const std::string message = "Hello" + world + "!";`  
3. `const std::string exclam = "!";`  
   `const std::string message = "Hello" + ", world" + exclam;`  
4. `const std::string message = "Hello" + ", world" + "!";`
- [ ] A. 1)  
- [ ] B. 1), 2)  
- [ ] C. 1), 2), 3)  
- [ ] D. 1), 2), 3), 4)

> **答案**：B  
> **解析**：选项 3) 和 4) 无效，因为不能直接对**字符串字面量**使用 `+` 运算符（`"Hello" + ", world"` 非法）。

### 4. 以下关于函数形参和实参的描述中，错误的是______。
- [ ] A. 非引用类型形参传递时复制实参值  
- [ ] B. 引用形参可避免复制开销  
- [ ] C. 非 `const` 引用形参可接受 `const` 引用实参  
- [ ] D. `const` 引用形参可接受非 `const` 引用实参  

> **答案**：C  
> **解析**：非 `const` 引用形参不能绑定到 `const` 引用实参（否则会破坏 `const` 语义）。

### 5. 关于模板函数的描述中，错误的是______。
- [ ] A. 实现泛型编程的语言设施  
- [ ] B. 定义时未知模板参数类型  
- [ ] C. 运行时才能确定模板参数类型  
- [ ] D. 不同模板参数生成不同实例  

> **答案**：C  
> **解析**：模板参数类型在**编译期**实例化时确定，而非运行时。

### 6. 关于类的保护标签的描述中，错误的是______。
- [ ] A. 定义成员可访问性  
- [ ] B. `public` 成员仅类外部可访问  
- [ ] C. `private` 成员仅类本身可访问  
- [ ] D. 保护标签可任意顺序多次出现  

> **答案**：B  
> **解析**：`public` 成员对类和外部均可访问。

### 7. 关于构造函数的描述中，正确的有______项。
1. 定义对象初始化方式  
2. 不能显式调用，创建对象时自动调用  
3. 必须定义在 `public` 下  
4. 与类同名且无返回类型  

- [ ] A. 1  
- [ ] B. 2  
- [ ] C. 3  
- [ ] D. 4  

> **答案**：C（1、2、4 正确）  
> **解析**：构造函数可以定义在 `private` 下（如单例模式），故 3) 错误。

### 8. 给定定义：
```cpp
static string const TIOBE[] = {"java", "C", "python", "c++", "c#", 
                "Visual Basic", "javascript", "PHP", "SQL", "R"};
string Lan[10];
```
以下能正确运行的是______。

- [ ] A. `TIOBE[0][0] = 'J';`
- [ ] B. `TIOBE[9] = "Go";`
- [ ] C. `copy(TIOBE, TIOBE+10, Lan);`
- [ ] D. `sort(TIOBE, TIOBE+10);`

> **答案**：C
> **解析**：TIOBE 是 const 数组，A/B/D 尝试修改其内容非法，copy 仅复制数据到 Lan 合法。

<br>

--------------------------------------------------------------------------

## 二、程序阅读题

### 1. 以下程序运行时, 如果输入: 1 2 3 1 1 2 3, 则输出为:
```cpp
#include <iostream>
#include <list>
using std::list;
using std::cin;
using std::cout;
using std::endl;
int main() {
	list<int> li;
	int i;
	while(cin >> i) li.push_back(i);
	list<int>::iterator iter;
	for(iter = li.begin(); iter != li.end(); iter++)
		if(*iter == 1) iter = li.erase(iter);
	for(iter = li.begin(); iter != li.end(); iter++)
		cout << *iter << " ";
	cout << endl;
	return 0;
}
```

<br>

> **答案**：2 3 1 2 3
> **解析**：程序在删除值为 `1` 的元素时，**迭代器的移动逻辑存在缺陷**，导致部分 `1` 未被正确删除。<font color=red>`erase` 返回下一个有效迭代器，但外层还有 `iter++`。</font>

<br>

### 2. 以下程序的运行结果是 ：
```cpp
#include <iostream>
using std::cout;
class Item {
public:
	int cnt;
	Item() : cnt(0) {}
};
class Store {
public:
	Store() {
		itm = new Item();
		cnt++;
	}
	Store(const Store& p) {
		itm = new Item();
		itm->cnt = p.itm->cnt++;
		cnt++;
	}
	Store& operator=(const Store& p) {
		if (this != &p) {
			delete itm;
			itm = new Item();
			itm->cnt = p.itm->cnt++;
		}
		return *this;
	}
	int getItem() { return itm->cnt; }
	static int getcnt() { return cnt; }
	~Store() {
		cnt--;
		delete itm;
	}
private:
	Item * itm;
	static int cnt;
};
int Store::cnt = 0;
int main() {
	Store p1, p2;
	p2 = p1;
	Store p3 = p2;
	cout << p1.getItem() + p2.getItem() + p1.getcnt() + p2.getcnt();
	return 0;
}
```

<br>

> **答案**：8
> **解析**：1 + 1 + 3 + 3

```cpp
    Store p1, p2;
    cout << p1.getItem() << p2.getItem() << p1.getcnt() << p2.getcnt() << endl; // 0022

	p2 = p1;
    cout << p1.getItem() << p2.getItem() << p1.getcnt() << p2.getcnt() << endl; // 1022

	Store p3 = p2;
	cout << p1.getItem() << p2.getItem() << p1.getcnt() << p2.getcnt() << endl; // 1133

```

<br>

#### C++ Operator Precedence
| Precedence | Operator         | Description                                      | Associativity   |
|------------|------------------|--------------------------------------------------|-----------------|
| 1          | `a::b`           | Scope resolution                                | Left-to-right   |
| 2          | `a++ a--`        | Suffix/postfix increment and decrement          |                 |
|            | `type(a)` `type(a)`| Functional cast                                 |                 |
|            | `a()`            | Function call                                   |                 |
|            | `a[]`            | Subscript                                       |                 |
|            | `a.b` `a->b`       | Member access                                   |                 |
| 3          | `++a` `--a`        | Prefix increment and decrement                  | Right-to-left   |
|            | `+a` `-a`          | Unary plus and minus                            |                 |
|            | `!a` `~a`          | Logical NOT and bitwise NOT                     |                 |
|            | `(type)a`        | C-style cast                                    |                 |
|            | `*a` `&a`          | Indirection (dereference)                       |                 |
|            | `&&a`            | Address-of                                      |                 |
|            | `sizeof`         | Size-of                                         |                 |
|            | `co_await`       | await-expression (C++20)                        |                 |
|            | `new` `~new[]`     | Dynamic memory allocation                       |                 |
|            | `delete` `~delete[]`| Dynamic memory deallocation                     |                 |
| 4          | `a.*b` `a->*b`     | Pointer-to-member                                | Left-to-right   |
| 5          | `a * b` `a / b` `a % b` | Multiplication, division, and remainder       |                 |
| 6          | `a + b` `a - b`    | Addition and subtraction                        |                 |
| 7          | `a << b` `a >> b`  | Bitwise left shift and right shift              |                 |
| 8          | `a <== b`        | Three-way comparison operator (since C++20)     |                 |
| 9          | `a < b` `a <= b` `a > b` `a >= b` | Relational operators <, <=, >, >= |              |
| 10         | `a == b` `a != b`  | Equality operators = and !=                     |                 |
| 11         | `a & b`          | Bitwise AND                                     |                 |
| 12         | `a ^ b`          | Bitwise XOR (exclusive or)                      |                 |
| 13         | `a \| b`         | Bitwise OR (inclusive or)                       |                 |
| 14         | `a && b`         | Logical AND                                     |                 |
| 15         | `a \|\| b`       | Logical OR                                      |                 |
|            | `a ? b : c`      | Ternary conditional                             | Right-to-left   |
|            | `throw`          | throw operator                                  |                 |
|            | `co_yield`       | yield-expression (C++20)                        |                 |
| 16         | `a = b`          | Direct assignment                               |                 |
|            | `a += b` `a -= b`  | Compound assignment by sum and difference       |                 |
|            | `a *= b` `a /= b` `a %= b` | Compound assignment by product, quotient, remainder |       |
|            | `a <<= b` `a >>= b`| Compound assignment by bitwise shift            |                 |
|            | `a &= b` `a ^= b` `a \|= b` | Compound assignment by bitwise AND, XOR, OR |              |
| 17         | `a, b`           | Comma                                           | Left-to-right   |


<br>

### 3. 以下程序的运行结果是 ：
```cpp
#include <iostream>
using std::ostream;
using std::cout;
class Point {
	friend ostream& operator<<(ostream&, const Point&);
public:
	Point(int i = 0, int j = 0) :x(i), y(j) {}
	Point& operator+=(Point p){
		this->x += p.x;
		this->y += p.y;
		return *this;
	}
private:
	int x, y;
};
Point operator+(const Point& p1, const Point& p2){
	Point p = p1;
	p += p2;
	return p;
}
ostream& operator<<(ostream& os, const Point& p){
	os << '(' << p.x << ", " << p.y << ')';
	return os;
}
int main(){
	Point p1(1, 2), p2 = 1, p3 = 2;
	p3 += p1 + p2;
	cout << p3;
	return 0;
}
```

<br>

**答案**：(4, 2) 
**解析**：`+`优先级高于`+=`。

<br>

### 4. 以下程序的运行结果是 ：
```cpp
#include <iostream>
using std::cout;
class X {
public:
	X(int i = 0) : x(i) {}
	int add(int i) const { return x + i; }
	virtual int multiply(int i, int j = 0) const { return x * i; }
protected:
	int x;
};
class Y : public X {
public:
	Y(int i = 0, int j = 0) : X(i), y(j) {}
	int add(int i, int j) const { return x + i + y + j; }
	int multiply(int i, int j) const { return x * j + y * i; }
private:
	int y;
};
int main(){
	Y y(5);
	const X& x = y;
	cout << x.add(5) << ' ' << x.multiply(5) << ' ';
	cout << y.add(5, 5) << ' ' << y.multiply(5, 5);
	return 0;
}
```

> **答案**：10 0 15 25
> **解析**：
> **虚函数覆盖**：派生类重写基类的虚函数；通过基类指针/引用调用时，实际调用的是派生类的实现（动态绑定）。
> **对象切片**：将派生类对象赋值给基类对象时，派生类特有的部分被"切掉"；只发生在**对象拷贝**时（如值传递、赋值），<font color=red>不适用于指针/引用</font>。
> 
> **当通过基类指针或引用调用虚函数时**：
> - **函数实现**由<font color=red>实际对象类型决定（动态绑定）</font>。
> - **默认参数值**<font color=red>由指针 / 引用的类型决定（静态绑定）</font>，而非实际对象类型。
>
> <br>
> 
>  - `x.add(5)`：
>    - 静态绑定到 `X::add`（非虚函数）
>    - 返回 `5 (x) + 5 = 10`
>  - `x.multiply(5)`：
>    - 动态绑定到 `Y::multiply`（虚函数覆盖）
>    - 但只传1个参数，使用默认参数 `j=0`
>    - 返回 `5 (x) * 0 + 0 (y) * 5 = 0`
>  - `y.add(5, 5)`：
>    - 调用 `Y::add`
>    - 返回 `5 + 5 + 0 + 5 = 15`
>  - `y.multiply(5, 5)`：
>    - 调用 `Y::multiply`
>    - 返回 `5 * 5 + 0 * 5 = 25`

<br>

-----------------------

## 三、程序填空题
下面的代码实现合并区间的功能。给定区间`[15,18], [2,6], [5,10], [1,3]`，合并后得到区间`[1,10], [15,18]`。源代码中区间使用类`Interval`实现；函数`merge_interval`实现了合并区间的功能。必要的头文件和`using`语句已经略去。

```cpp
class Interval{
public:
	int start, end;
	Interval____(1)____ ; 
};
typedef vector<Interval> Intervals;
bool compare_interval(const Interval& a, const Interval& b){
	____(2)____ ; 
}
Intervals merge_intervals(Intervals & intervals){
	Intervals merged;
	if ( ____(3)____ ) return merged; 
	sort( ____(4)____ );
	for(std::size_t idx = 0; ____(5)____ ; ++idx){
		const Interval& interval = intervals[idx];
		if ( ____(6)____ )
			merged.back().end = std::max(interval.end, merged.back().end);
		else
			____(7)____ ;
	}
	return merged;
}
int main(){
	Intervals vec = {
		Interval(15, 18), Interval(2, 6), Interval(5, 10), Interval(1, 3)
	};
	Intervals merged = merge_intervals(vec);
	for(std::size_t idx = 0; idx < merged.size(); ++idx){
		____(8)____ ;
		std::cout << "[" << interval.start << "," << interval.end << "]" << ",";
	};
	return 0;
}
```

<br>

**答案**：
```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

class Interval{
public:
	int start, end;
	Interval(int a, int b) { start = a; end = b; } ;                 // (1)
};
typedef vector<Interval> Intervals;
bool compare_interval(const Interval& a, const Interval& b){
	return a.start < b.start;                                        // (2)
}
Intervals merge_intervals(Intervals & intervals){
	Intervals merged;
	if ( intervals.empty() ) return merged;                          // (3)
	sort( intervals.begin(), intervals.end(), compare_interval);     // (4)
	for(std::size_t idx = 0; idx < intervals.size() ; ++idx){        // (5)
		const Interval& interval = intervals[idx];
		if ( !merged.empty() && merged.back().start < interval.start
                             && merged.back().end > interval.start ) // (6)
			merged.back().end = std::max(interval.end, merged.back().end);
		else
			merged.push_back(interval);                              // (7)
	}
	return merged;
}
int main(){
	Intervals vec = {
		Interval(15, 18), Interval(2, 6), Interval(5, 10), Interval(1, 3)
	};
	Intervals merged = merge_intervals(vec);
	for(std::size_t idx = 0; idx < merged.size(); ++idx){
		const Interval& interval = merged[idx];                      // (8)
		std::cout << "[" << interval.start << "," << interval.end << "]" << ",";
	};
	return 0;
}
```

<br>

------------

## 四、编程题
1．编写模板函数selectSort 实现对区间`[begin,end)`之间的进行选择排序。

选择排序的基本思想是：首先在整个选出序列中最小的元素，将它与序列的第一个交换位置；然后再次从余下的序列中选出最小的结点，将其与序列的第二个元素交换位置；……；直到整个序列完成排序。

**答案**：
```cpp
#include <algorithm> // for std::iter_swap

template <typename Iterator>
void selectSort(Iterator begin, Iterator end) {
    for (Iterator i = begin; i != end; ++i) {
        // 找到[i, end)区间内的最小元素
        Iterator min_pos = i;
        for (Iterator j = i + 1; j != end; ++j) {
            if (*j < *min_pos) {
                min_pos = j;
            }
        }
        // 将最小元素交换到当前位置
        if (i != min_pos) {
            std::iter_swap(i, min_pos);
        }
    }
}
```

<br>

2．按要求用C++实现表示公司的类Company，表示雇员的类Employee，表示经理的类Manage 和表示程序员的类Programmer。每个公司有若干位雇员，雇员分为两类：经理和程序员。公司为每位雇员发放工资和分红，每位雇员根据工作时长、加班时长和股票数量计算工资。经理的单位时长工作工资是200，加班无收入，有奖金收入；程序员的单位时长工作工资是150，单位时长加班工资是300，无股票收入。以下为具体要求：

1）类Company 包含一个记录雇员信息的变量ep，以及增加雇员的函数AddEmployee（Employee* e）,减少雇员的函数RemoveEmployee（string name）,输出所有雇员姓名和收入的函数Print,以及其析构函数。

2）类Employee 是经理类Manage 和程序员类Programmer 的基类，包含一个记录雇员姓名的变量n，一个雇员姓名为参数的构造函数，一个计算雇员收入的虚函数salary,以及其虚析构函数。

3）类Manage 包含一个记录工作时间的变量hours 和记录奖金的变量bonus，一个以姓名、工作时长和奖金为参数的构造函数，以及计算雇员收入的函数salary。

4）类Programmer 包含一个记录工作时长的变量hours 和加班时长的变量overtime，一个以姓名、工作时长和加班时长为参数的构造函数以及计算雇员收入的函数salary。

测试程序如下：
```cpp
int main(){
	Company cp;
	cp.AddEmployee(new Manager("Wang",20,500));
	cp.AddEmployee(new Programmer("Chen",20,10));
	cp.AddEmployee(new Programmer("Zhao",30,0));
	cp.RemoveEmployee("Chen");
	cp.AddEmployee(new Programmer("Lin",15,5));
	cp.Print();
	return 0;
}
```
输出：
```
Wang:4500
Zhao:4500 // 原题为6000有误
Lin:3750 // 原题为4500有误
```

**豆包写的答案**：
```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

class Employee {
protected:
    string n;
public:
    Employee(string name) : n(name) {}
    virtual double salary() const = 0;
    virtual ~Employee() {}
    string getName() const { return n; }
};

class Manager : public Employee {
private:
    double hours;
    double bonus;
public:
    Manager(string name, double h, double b) : Employee(name), hours(h), bonus(b) {}
    double salary() const override {
        return hours * 200 + bonus;
    }
};

class Programmer : public Employee {
private:
    double hours;
    double overtime;
public:
    Programmer(string name, double h, double ot) : Employee(name), hours(h), overtime(ot) {}
    double salary() const override {
        return hours * 150 + overtime * 300;
    }
};

class Company {
private:
    vector<Employee*> ep;
public:
    void AddEmployee(Employee* e) {
        ep.push_back(e);
    }
    void RemoveEmployee(string name) {
        for (auto it = ep.begin(); it != ep.end(); ) {
            if ((*it)->getName() == name) {
                //delete *it;
                it = ep.erase(it); // 修正：正确处理迭代器
            } else {
                ++it;
            }
        }
    }
    void Print() const {
        for (auto e : ep) {
            cout << e->getName() << ":" << e->salary() << endl;
        }
    }
    ~Company() {
        for (auto e : ep) {
            delete e;
        }
    }
};

int main() {
    Company cp;
    cp.AddEmployee(new Manager("Wang", 20, 500));
    cp.AddEmployee(new Programmer("Chen", 20, 10));
    cp.AddEmployee(new Programmer("Zhao", 30, 0));
    cp.RemoveEmployee("Chen");
    cp.AddEmployee(new Programmer("Lin", 15, 5));
    cp.Print();
    return 0;
}    
```


<br>

----------------------------------------------------------

# 2021~2022 学年第二学期期末考试试卷

## 一、选择题

### 1. 如果有`#include <string>`，则以下定义错误的是：
- [ ] A. `const std::string message;`
- [ ] B. `const std::string hello("Hello");`
- [ ] C. `const std::string exclam(5, "!");`
- [ ] D. `const std::string s = "world";`
`const std::string msg(s.begin()+1, s.end()-1);`

> **答案：C**  
> **解析**：`std::string exclam(5, "!");` 是错误的，`string` 的构造函数 `(count, char)` 需要传入**字符**（如 `'!'`），而非字符串 `"!"`。  
> - A：合法（默认构造空字符串）。  
> - B：合法（用字符串字面量初始化）。  
> - D：合法（用迭代器范围构造子串 `"orl"`）。

### 2. 下列四行代码中，正确的有几行: 
`const int buf;`
`int cnt = 0;`
`const int sz = cnt;`
`++cnt; ++sz;`
- [ ] A. 1 
- [ ] B. 2
- [ ] C. 3
- [ ] D. 4

> **答案：B（2行正确）**  
> **解析**：
> - 行1 ❌：`const` 变量必须初始化。  
> - 行2 ✅：正确声明并初始化变量。  
> - 行3 ✅：用变量初始化 `const` 合法。  
> - 行4 ❌：`sz` 是 `const`，不可修改。

### 3. 下列三对函数中，能正确重载的的有：
(a) `int calc(int&, int&);`  
`int calc(const int&, const int&);`
(b) `int get();`
`double get();`
(c) `int* reset(int*);`
`double* reset(double*);`
- [ ] A. abc
- [ ] B. ac
- [ ] C. bc
- [ ] D. c

> **答案：~~D~~ B**  
> **解析**：  
> - (a) ~~❌：引用和常量引用冲突，调用时无法区分。~~ ✅：参数类型不同 
> - (b) ❌：仅返回值不同不是合法重载。  
> - (c) ✅：参数类型不同（`int*` vs `double*`）。

#### 函数重载

- 名称相同，但是**形参长度不一样或形参的类型排列不一样**，这样的函数称为重载函数。
- 为什么<font color=red>不把函数的返回值也作为函数重载的依据</font>？因为调用时不能指定类型信息，**编译器**不知道你要调用哪个函数。

### 4. 对下面的代码进行编译、链接和运行，以下说法中哪一项是正确的？
```cpp
#include <iostream>
class A {
private:
	int value_;
public:
	A(int v) :value_(v) { std::cout << "ctor A "; }
	~A() { std::cout << "dtor ~A\n"; }
};
int main()
{
	A a[10];
	return 0;
}
```
- [ ] A. 编译错误
- [ ] B. 链接错误
- [ ] C. 程序可正常运行，输出`ctor A dtor ~A`
- [ ] D. 程序可正常运行，但没有输出

> **答案：A（编译错误）**  
> **解析**：  
> `A a[10];` 需要 `A` 类的默认构造函数，但题目中只有 `A(int v)`，因此编译失败。  
> **修正**：添加 `A() = default;` 或改为 `A(int v = 0)`。

### 5. 以下选项描述了`vector`类型与`list`类型的相同之处，其中错误的是：
- [ ] A. `vector`和`list`都可用于保存批量的同类数据
- [ ] B. `vector`对象和`list`对象的大小可以按需增长
- [ ] C. `vector`和`list`都支持`begin()`, `end()`和`push_back()`操作
- [ ] D. `vector`对象和`list`对象都可使用标准库算法`sort()`进行原地排序

> **答案：D**  
> **解析**：`list` 不能直接用 `std::sort()`（需用 `list::sort()`），因其迭代器是双向的，而 `std::sort` 需随机访问迭代器。其他选项均正确。

### 6. 以下伪代码描述了C++的异常处理机制，选项中错误的是: 
```cpp
try {
	if(cond) throw exception
	block A
}
catch (exception){
	block B
}
block C
```
- [ ] A. 可能引发异常的程序代码应该放置于`try`模块中，否则`catch`模块无法捕获异常
- [ ] B. 如果条件`cond`满足，则先执行语句块block A，再执行语句块block B
- [ ] C. 如果条件`cond`不满足，则执行语句块block A，语句块block B不会执行
- [ ] D. 无论条件`cond`是否满足，语句块block C都会执行

> **答案：B**  
> **解析**：  
> - B ❌：`throw` 会跳过 `block A`，直接执行 `block B`。  
> - A ✅：异常需在 `try` 中抛出。  
> - C ✅：无异常时跳过 `catch`。  
> - D ✅：`block C` 总会执行。

### 7. 关于虚函数的描述中，哪些说法是正确的？
①通常虚函数的运行开销要小；
②虚函数意味着额外的空间开销和时间开销；
③虚函数是静态绑定的；
④虚函数是动态绑定的；
- [ ] A. ①③
- [ ] B. ②③
- [ ] C. ①④
- [ ] D. ②④

> **答案：D（②④）**  
> **解析**：  
> - ② ✅：虚表占用空间，间接调用增加时间开销。  
> - ④ ✅：虚函数通过虚表动态绑定。  
> - ① ❌：虚函数比普通函数慢。  
> - ③ ❌：虚函数是动态绑定。

### 8. 下面关于`delete`描述，错误的一项是：
- [ ] A. `delete`必须用于`new`返回的指针
- [ ] B. 使用`delete`删除对象时，会自动调用析构函数
- [ ] C. 对一个指针可以多次使用`delete`运算符
- [ ] D. 删除指针数组时，需要使用“`delete [] 指针`”的形式

> **答案：C**  
> **解析**：  
> - C ❌：多次 `delete` 同一指针是未定义行为。  
> - A/B/D ✅：均正确描述 `delete` 的用法。

<br>

-----

## 二、程序阅读题

### 2.1 以下程序的运行结果是 ：
```cpp
void f(int& x, int *y, int z) {
	z = x + *y / 2;
	*y = x + z / 2;
	x = *y + z / 2;
}
int main() {
	int a = 5, b = 7, c = 11;
	f(a, &b, c);
	cout << a << ',' << b << ',' << c;
	return 0;
}
```
> **答案**：13,9,11
```cpp
void f(int& x, int *y, int z) {    // 5, 7, 11
	z = x + *y / 2;                // z = 8, c = 11
	*y = x + z / 2;                // y = 9, b = 9
	x = *y + z / 2;                // x = 13, a = 13
}
```

<br>

### 2.2 以下程序的运行结果是 ：
```cpp
class Base {
	char c1, c2;
public:
	Base(char n = 'a') :c1(n), c2(n + 2) {}
	virtual ~Base() { cout << c1 << c2 << '\n'; }
};
class Derived :public Base {
	char c3;
public:
	Derived(char n = 'A') :Base(n + 1), c3(n) {}
	~Derived() { cout << c3; }
};
int main() {
	Derived* a = new Derived[2];
	delete[] a;
}
```

> **答案**：
> ```
> ABD
> ABD
> ```

<br>

### 2.3 以下程序的运行结果是 ：
```cpp
class Abc
{
	int value_;
	static const int SPAN = 0x64;
public:
	static int seq;
	Abc() :value_(++seq) {}
	Abc(const Abc& rhs) :value_(rhs.value_ + SPAN) { ++seq; }
	Abc& operator=(const Abc& rhs) {
		seq++;
		value_ = rhs.value_ / 2;
		return *this;
	}
	int value() const { return value_; }
};
int Abc::seq;
int main()
{
	Abc m, n, p, q(p);
	m = q;
	cout << p.seq << '\n';
	cout << m.value() << '\n';
}
```

> **答案**：
> ```
> 5
> 51
> ```
```cpp
int Abc::seq;                  // seq = 0
int main()
{
	Abc m, n, p, q(p);
		// m.value_ = 1, seq = 1; n.value_ = 2, seq = 2;
		// p.value_ = 3, seq = 3; q.value_ = 3 + (6*16+4) = 103, seq = 4
	m = q;                     // m.value_ = 51, seq = 5
	cout << p.seq << '\n';     // 5
	cout << m.value() << '\n'; // 51
}
```

<br>

### 2.4 以下程序的运行结果是 ：
```cpp
class Value {
	int value_;
public:
	Value(int v = 0) : value_(v % 7) {}
	int value() const { return value_; }
};
bool filter(Value const& v) {
	cout << v.value() << ' ';
	return v.value() % 5 == 0;
}
void output(Value const& v) {
	cout << v.value() << ' ';
}
int main() {
	int a[] = { 20, 25, 30, 35, 40, 45, 50 };
	vector<Value> values(a, a + sizeof a / sizeof a[0]);
	vector<Value> filtered(values.size() / 2);
	copy_if(values.begin(), values.end(), back_inserter(filtered), filter);
	cout << '\n';
	for (vector<Value>::iterator itr = filtered.begin(); itr != filtered.end(); itr++)
		output(*itr);
}
```

> **答案**：
> ```
> 6 4 2 0 5 3 1 
> 0 0 0 0 5
> ```
```cpp
int main() {
	int a[] = { 20, 25, 30, 35, 40, 45, 50 };
	vector<Value> values(a, a + sizeof a / sizeof a[0]);
		// values = { 6, 4, 2, 0, 5, 3, 1 }
	vector<Value> filtered(values.size() / 2);
		// filtered = { 0, 0, 0 }
	copy_if(values.begin(), values.end(), back_inserter(filtered), filter);
		// filtered = { 0, 0, 0, 0, 5 }; cout << "6 4 2 0 5 3 1 ";
	cout << '\n';
	for (vector<Value>::iterator itr = filtered.begin(); itr != filtered.end(); itr++)
		output(*itr);
}
```

<br>

---------------

## 三、程序填空题

循环队列就是将队列存储空间的最后一个位置绕到第一个位置，形成逻辑上的环状空间，供队列循环使用。在循环队列结构中，当存储空间的最后一个位置已被使用而要执行进队操作时，只需存储空间的第一个位置空闲，便可将元素加入到第一个位置，即将存储空间的第一个位置作为队尾。循环队列可以更简单地防止伪溢出的发生，但队列大小是固定的。
在循环队列中，当队列为空时，有`front=rear`，而当所有队列空间全占满时，也有`front=rear`。为了区别这两种情况，规定循环队列最多只能有`MaxSize-1`个队列元素，当循环队列中只剩下一个空的存储单元时，就判定队列已满。因此，队列判空的条件是`front=rear`，而队列判满的条件是`front=(rear+1)%MaxSize`。
以下程序使用一个大小为`(N+1)`的`vector`实现最多能容纳N个元素的循环队列类，并且提供队列的入队、出队等操作。程序的输出为：
```
2
3
<2><3><1>
```

```cpp
____1____
class LoopQueue {
public:
	typedef typename vector<T>::size_type size_type;
	LoopQueue(int capacity) ____2____ { first = last = 0; }
	bool isEmpty()const { return first == last; }
	bool isFull()const { return (last + 1) % data.size() == first; }
	size_type getLength()const {
		if ( ____3____ ) return last - first;
		return last - first + data.size();
	}
	bool dequeue(T& e) {
		if (isEmpty()) return false;
		____4____ ;
		____5____ ;
		return true;
	}
	bool enqueue(const T& e) {
		if (isFull()) return false;
		____6____ ;
		____7____ ;
		return true;
	}
	void print() {
		size_type i;
		for (i = first; i != last; i = (i + 1) % data.size()) {
			____8____ ;
		}
		cout << endl;
	}
private:
	vector<T> data;
	size_type first, last;
};
int main()
{
	int a;
	LoopQueue<int> qu(3);
	for (int i = 1; i < 6; i++) {
		qu.enqueue(i);
	}
	qu.dequeue(a);
	cout << qu.getLength() << endl;
	qu.enqueue(a);
	cout << qu.getLength() << endl;
	qu.print();
	return 0;
}
```

**答案**：

```cpp
template <typename T>                                                  // (1)
class LoopQueue {
public:
	typedef typename vector<T>::size_type size_type;
	LoopQueue(int capacity) : data(capacity + 1) { first = last = 0; } // (2)
		// 构造函数需要初始化 data 为 capacity + 1 的大小，以满足循环队列最多容纳 capacity 个元素的规则
	bool isEmpty() const { return first == last; }
	bool isFull() const { return (last + 1) % data.size() == first; }
	size_type getLength() const {
		if ( first <= last ) return last - first;                      // (3)
		// getLength() 需要根据 first 和 last 的相对位置计算队列长度
		// 如果 last >= first，直接返回 last - first；否则需要加上 data.size()
		return last - first + data.size();
	}
	bool dequeue(T& e) {
		if (isEmpty()) return false;
		e = data[first] ;                   // (4) 出队时需要先获取队首元素的值
		first = (first + 1) % data.size() ; // (5) 出队后需要将 first 指针向前移动一位，取模运算实现循环
		return true;
	}
	bool enqueue(const T& e) {
		if (isFull()) return false;
		data[last] = e ;                    // (6) 入队时需要将元素放入 last 指向的位置
		last = (last + 1) % data.size() ;   // (7) 入队后需要将 last 指针向前移动一位，取模运算实现循环
		return true;
	}
	void print() {
		size_type i;
		for (i = first; i != last; i = (i + 1) % data.size()) {
			cout << '<' << data[i] << '>' ;                        // (8)
		}
		cout << endl;
	}
private:
	vector<T> data;
	size_type first, last;
};
int main()
{
	int a;
	LoopQueue<int> qu(3);           // 初始化队列大小为 3（实际 vector 大小为 4）。
	for (int i = 1; i < 6; i++) {   // 尝试入队 1, 2, 3, 4, 5，但最多容纳 3 个元素，故只有 1, 2, 3 入队成功
		qu.enqueue(i);
	}
	qu.dequeue(a);                  // 出队一个元素（1），队列变为 [2, 3]
	cout << qu.getLength() << endl; // 输出队列长度 2
	qu.enqueue(a);                  // 将出队的元素 1 重新入队，队列变为 [2, 3, 1]
	cout << qu.getLength() << endl; // 输出队列长度 3
	qu.print();                     // 打印队列 <2><3><1>
	return 0;
}
```

<br>

------------------

## 四、编程题

### 1. 编写模板函数`Rotate(begin, mid, end)`。
模板函数`Rotate`循环左移区间`[begin, end)`中的每个元素，使`mid`指向的元素成为区间的第一个元素，移出的元素循环放至区间末尾。其中，`begin`, `mid`和`end`为前向迭代器。
以下为测试程序（头文件和`using`声明省略）：
```cpp
int main() {
	vector<int> v;

	for (int i = 1; i < 10; ++i) v.push_back(i);
	Rotate(v.begin(), v.begin() + 3, v.end());

	cout << "v contains:";
	vector<int>::const_iterator it;
	for (it = v.begin(); it != v.end(); ++it)
	cout << ' ' << *it;
	cout << endl;

	return 0;
}
```
该测试程序的输出是：
```
v contains: 4 5 6 7 8 9 1 2 3
```

<br>

### 2. 夏令营选拔。对报名人员进行笔试，分数达到面试分数线的人员进入面试。面试分数线根据计划录取人数的150%划定，即如果计划录取m名，则面试分数线为排名第m×150%（向下取整）名选手的分数，不低于面试分数线的所有人员进入面试。编写程序划定面试分数线，并输出所有进入面试人员的报名号和笔试成绩。
**以下是程序运行示例：**
**输入**
```
Enter candidates' info:
1000 90
3239 88
2390 95
7231 84
1005 95
1001 88
^Z
Enter the number of summer camps to be recruited: 3
```
**输出**
```
The minimum passing score: 88
Number of interviewees: 5
Info of the interviewees:
1005 95
2390 95
1000 90
1001 88
3239 88
```
**【示例说明】**
m×150%=3×150%=4.5，向下取整后为4。保证4个人进入面试的分数线为88，但因为88有重分，根据题意，分数大于等于88的选手都可以进入面试，故最终有5个人进入面试。
**输入数据：**报名人员信息每行包括两个数据，中间用一个空格隔开，分别是报名号 （字符串类型且各不相同）和笔试成绩(0≤成绩≤100)。输入的计划招募数m保证m×150%向下取整后小于等于报名总人数。
**输出数据：**按照笔试成绩从高到低输出，如果成绩相同，则按报名号从小到大输出。
**要求：**定义candidate结构保存单个报名人员的信息，定义candidates类保存所有报名人员的信息。candidates类支持如下操作：
1）成员函数readinfo()读入所有报名人员信息；
2）成员函数sort_by_score_ID()对所有人员信息先按照成绩从高到低排序，成绩相同的按照报名号从小到大排序；
3）成员函数calculate()计算面试分数线及入围人数；
4）成员函数output()输出所有入围人员信息；
5）其它成员函数请根据测试代码要求定义。
请给出candidates.h和candidates.cpp的完整代码。
测试代码如下（保存在main.cpp中）：
```cpp
#include "candidates.h"
using std::cin; using std::cout;
using std::endl;
int main()
{
	candidates cs;
	cout << "Enter candidates' info: " << endl;
	cs.readinfo(cin);
	cs.sort_by_score_ID();

	cout << "Enter the number of summer camps to be recruited: ";
	int n;
	cin >> n;
	cs.calculate(n);
	cout << "The minimum passing score: " << cs.get_mps() << endl;
	cout << "Number of interviewees: " << cs.get_num() << endl;
	cout << "Info of the interviewees: " << endl;
	cs.output(cout);

	return 0;
}
```

<br>

------------

# 2022-2023 学年第二学期期末线上考试模拟试卷

## 一、选择题

### 1. 类`Demo`的复制构造函数的原型是下面哪一项？
- [ ] A.	`Demo(Demo& rhs)`
- [ ] B.	`Demo(const Demo& rhs)`
- [ ] C. 	`Demo& Demo(Demo& rhs)`
- [ ] D.	`Demo& Demo(const Demo& rhs)` 

> **答案**：B
> **解析**：复制构造函数的正确语法是`类名(const 类名&)`，必须使用const引用参数，构造函数没有返回类型

### 2. 以下语句有效的是: 
① 	`vector<int> vs;`
  	`for(int i = 0; i < vs.size(); i++)  cout << vs[i];`
②	`string vs;`
  	`for(int i = 0; i < vs.size(); i++)  cout << vs[i];`
③	`list<int> vs;`
  	`for(int i = 0; i < vs.size(); i++)  cout << vs[i];`
- [ ] A. ①
- [ ] B. ①②	
- [ ] C. ①③	
- [ ] D. ①②③

> **答案**：B
> **解析**：
> - ① vector支持`operator[]`访问 ✔️
> - ② string支持`operator[]`访问 ✔️
> - ③ list不支持随机访问（无`operator[]`） ✖️

### 3、下列关于运算符重载的描述中，错误的是_______。
A）运算符重载不可以改变操作数的个数；
B）运算符重载不可以改变运算符的功能；
C）运算符重载不可以改变结合方向；
D）运算符重载不可以改变运算优先级。

> **答案**：B
> **解析**：
> - 运算符重载可以改变功能语义，但不可改变操作数个数、结合方向和优先级
> - <font color=red>结合方向是运算符的固有属性，运算符优先级是语言规定的</font>

### 4、定义析构函数时，应该注意_______。
A）无形参，也不可重载；
B）返回类型是 `void` 类型；
C）其名与类名完全相同；
D）	函数体中必须有 `delete` 语句。

> **答案**：A
> **解析**：析构函数没有参数，不能被重载，函数体中不一定需要delete语句；析构函数名是在类名前加`~`

<br>

-------------------

## 二、程序阅读题

### 1、写出下面程序的运行结果，并简单说明理由。
```cpp
#include <iostream>
#include <string>
using std::cout;		
using std::string;
using std::endl;
class Str{
	string s;
	static int Count;
public:
	Str(string str = string()) : s(str) { Count++; }
	void extend(string str) { s += str;}
	string getStr() const { return s;}
	static int getCount() const { return Count; } // 报错：静态成员函数上不允许使用类型限定符
};
int Str::Count = 0;
int main() 
{ 
	Str str[3], a("0");
	for(int i = 0; i < 3; i++)
		str[i].extend("1");
	cout << a.getCount() << " " << a.getStr() << endl;
	return 0; 
}
```

> **答案**：4 0

<br>

### 2、写出下面程序的运行结果。
```cpp
#include <iostream>
using std::cout;		
using std::endl;
class B{
public:
	B(int a0 = 0, int b0 = 0) : a(a0), b(b0) {}
	int AR() const { return a*b; }
	bool operator < (const B& b) { return AR() < b.AR(); }
	bool operator == (const B& b) { return AR() == b.AR(); }
	bool operator == (int n) { return AR() == n; }
private:
	int a, b;
};
template <typename T>
T* bs( T* a, int n, const T& k) {
	int b = 0, e = n-1, m;
	while(b <= e) {
		m = (b+e)/2;
		if(a[m] == k) break;
		else if (a[m] < k) b = m+1;
		else e = m-1;
	}
	if(b <= e) 
       return &a[m];
	else 
       return NULL;
}
int main() 
{ 
	B b[] = {B(1,2), B(3,4), B(5,6)};
	B* k = bs(b, 3, B(2,6));
	if(k != NULL)
		cout << k->AR() << endl;
	else
		cout << "Can not find." << endl;
	return 0; 
}
```

> **答案**：12

<br>

-------------

## 三、程序填空题

### 1、下面的代码计算最大连续子串之和。给定数组`[-2,1,-3,4,-1,2,1,-5,4]`,其最大连续字串为`[4,-1,2,1]`，最大连续子串和为6。函数`max_subarray`，通过计算后返回数组`arr`中最大字串的位置。
```cpp
void max_subarray(int arr[], int len,  int *begin, int *end) {
	int i, new_begin;
	int subvalue = arr[0], maxvalue = arr[0];
	____①____; 
	for (i = 1; i < len; i++) {
		if (subvalue > 0) {			
			subvalue +=	arr[i];
		} else {
			____②____;
			new_begin = i;		
		}
		if (maxvalue < subvalue) {		
			____③____;
			*begin = new_begin;
			*end = i;
		}
	}
}
```

**答案**：
```cpp
void max_subarray(int arr[], int len, int *begin, int *end) {
    int i, new_begin;
    int subvalue = arr[0], maxvalue = arr[0];
    new_begin = 0;                     // ① 初始化new_begin
    for (i = 1; i < len; i++) {
        if (subvalue > 0) {            
            subvalue += arr[i];
        } else {
            subvalue = arr[i];         // ② 重新开始计算子串和
            new_begin = i;        
        }
        if (maxvalue < subvalue) {        
            maxvalue = subvalue;       // ③ 更新最大值
            *begin = new_begin;
            *end = i;
        }
    }
}
```


<br>

### 2、下面是选择排序的代码，其核心是每次从没有排序的元素中，挑选出最小的一个，然后将其放在正确的位置上。经过选择排序之后，数组的元素按照从小到大的顺序排列。
```cpp
template <class T> void swap ( T& a, T& b ) {
  T c(a); a=b; b=c;
}
template <class T> void SelectionSort(T list[], int start, int end) {
	int i, j, iMin;
	for(j = start; j <= end-1; j++) {
		// assume the min is the first element 
		____①____
		for(i = j+1; i <= end; i++) {
			if ( ____②____ ) {
				iMin = i;
			}
		}
		if (iMin != j) {
			swap( ____③____ );
		}
	}
}
```

**答案**：
```cpp
template <class T> void swap ( T& a, T& b ) {
  T c(a); a=b; b=c;
}
template <class T> void SelectionSort(T list[], int start, int end) {
	int i, j, iMin;
	for(j = start; j <= end-1; j++) {
		// assume the min is the first element 
		iMin = j;                                        // (1)
		for(i = j+1; i <= end; i++) {
			if ( list[iMin] > list[i] ) {                // (2)
				iMin = i;
			}
		}
		if (iMin != j) {
			swap( list[iMin], list[j] );                 // (3)
		}
	}
}
```

<br>

---------------

## 四、编程题

### 1、编写模板函数`em_reverse(first, last)`。
模板函数实现反转区间`[first, last)`之间的任意元素`value`，`reverse`函数买有返回值。注意，编写的`em_reverse`函数必须适用于`vector`类型和`list`类型的容器；而且不能调用其他标准库提供的`*_swap`或`swap_*`函数。如有必要，可以补写一个`em_swap`模板函数。
p以下为测试程序片段
```cpp
vector<int> v = {50,40,30,20,10};
em_reverse(std::begin(v), std::end(v));//v的值为10,20,30,40,50
for(const auto & value: v)
	cout << value << " ";
cout << "\n";
```

该测试程序片段的输出是
```
10 20 30 40 50
```

<br>

### 2、实现一个可以表示任意范围的整数类。提示：
1）整数类内部的数据可以表示为若干个字节；
2）整数类支持加法、乘法操作；
3）整数类支持输入、输出重载操作。
整数类的测试代码`testInteger()`和运行结果如下，请添加相关的代码。
```cpp
//File Integer.h
//编写的代码插入在此处

#include "integer.h"
void testInteger(){
	Integer a,b,c,d,e;
	std::cin>>a>>b>>c;
	d = c-a;
	e = d*a;
	std::cout << " d:" << d << " e:" << e <<"\n";
}
int main()
{
	testInteger();
	return 0;
}
```
程序的输出为：
```
Input an Integer：1111111
Input an Integer：8888888
Input an Integer：7777777
d:6666666 e: 8641973580247
```


