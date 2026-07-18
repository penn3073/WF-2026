试想一下，如果需要添加新的功能，比如支持圆括号操作，那么设计者不得不在代码中继续添加新的分支，这样做非常烦琐，不利于程序的扩展。本节将利用泛型来解决这个问题，设计一个计算器通用程序框架。

解决上面问题的思路是，根据运算符的名字来自动创建相应运算符类对象。为此，实现一个类注册的机制：设计者在完成一个运算符类的定义后能够以运算符的名字来注册这个类，然后使用者根据运算符的名字来选择运算符类。使用如下数据结构实现：

C++

```
map<char, function<unique_ptr<Operator>()>> ms_operator;
```

上面代码定义了一个 `map` 类型（见 11.2.3 节）对象，该对象的关键字为 `char` 类型，值为一个 `function` 对象（见 11.3.4 节）。该 `function` 对象的调用类型为无参且返回一个指向 `Operator` 类型的 `unique_ptr` 对象。这意味着，只要调用和 `char` 绑定的 `function` 对象，便可以自动生成一个指向该运算符类型的 `unique_ptr`。例如，下面代码将自动注册 `Plus` 类：

C++

```
ms_operator.emplace('+', [](){return make_unique<Plus>();});
```

`emplace` 函数（见 11.2.1 节）用于向 `map` 插入一个 `pair` 类型的元素，其中关键字为 `char` 类型，值为一个用 lambda 表达式初始化的 `function` 对象。这样便可以根据运算符名字自动创建该运算符类对象：

C++

```
unique_ptr<Operator> oo = ms_operator['+']();
```

上面代码在创建指向 `Operator` 类对象的 `unique_ptr` 指针对象 `oo` 过程中，首先调用 `map` 类对象 `ms_operator` 的下标运算符（见 11.2 节），此下标运算符通过 `function` 对象会进一步调用与之绑定的 lambda 表达式，并通过 `make_unique` 函数（见 9.3.5 节）返回一个 `unique_ptr` 类型的右值对象。最后，编译器通过该右值对象以移动构造方式（见 8.2.3 节）构造 `unique_ptr` 对象 `oo`。

为了进一步方便用户自动注册运算符类，下面实现一个对象工厂（object factory），程序代码如下：

**代码清单 12.2 Operator 类对象工厂**

C++

```
class Factory{
public:
    template <typename T>
    struct RegisterClass {
        RegisterClass(char opr){
            Factory::ms_operator.emplace(opr, []{return make_unique<T>();});
        }//在 Factory 静态成员 ms_operator 作用域范围内，可以直接访问
    };
    static unique_ptr<Operator> create(char opr){
        auto it = ms_operator.find(opr);
        if(it != ms_operator.end())
            return it->second();  //调用与 opr 相关联的 lambda 表达式
        return nullptr;
    }
private:                      //静态成员
    static map<char, function<unique_ptr<Operator>()>> ms_operator;
};
#define REGISTRAR(T, Key) Factory::RegisterClass<T> reg_##T(Key);
map<char, function<unique_ptr<Operator>()>> Factory::ms_operator;
```

对象工厂 `Factory` 通过其嵌套类 `RegisterClass` 的构造函数实现对其静态成员 `ms_operator` 的类型注册功能。为了方便类型的注册，通过宏 `REGISTRAR` 创建一个嵌套类 `RegisterClass` 的全局对象，同时完成类型 `T` 的注册。例如，下面的代码用来注册 `Plus` 类：

C++

```
REGISTRAR(Plus, '+');
```

该代码等价于：

C++

```
Factory::RegisterClass<Plus> reg_Plus('+');
```

`##` 用来连接两个语言符号，产生一个对象名（见 5.8.1 节）。至此，完成了 `Plus` 类的自动注册。利用同样的方法，完成其他几个运算符类的注册：

C++

```
REGISTRAR(Minus, '-');
REGISTRAR(Multiply, '*');
REGISTRAR(Divide, '/');
REGISTRAR(Equal, '=');
```

在 `Factory` 类的成员函数 `create` 中，`it->second()` 用来调用与形参 `opr` 相关联的 lambda 表达式，进而返回一个已注册类型的对象。如果形参 `opr` 是未注册的运算符，则返回一个 `nullptr`。

当完成了上述工作之后，可以修改 `Calculator` 类的 `doIt` 函数：

C++

```
double Calculator::doIt(const string &exp){
    for(auto it = exp.begin(); it != exp.end(); ){
        if(isNum(it))
            m_num.push(readNum(it));
        else {
            auto oo = Factory::create(*it++);          //产生一个当前运算符类对象
            while (oo->precedence() <= m_opr.top()->precedence()){
                if (m_opr.top()->symbol() == '#')
                    break;
                calculate();
            }
            if (oo->symbol() != '=')
                m_opr.push(std::move(oo));
        }
    }
    double result = m_num.top();
    m_num.pop();
    return result;
}
```

上面第 6 行代码调用 `Factory::create` 函数，用来构造相应类型的对象。与修改前的 `doIt` 函数相比，改进后的版本更加简洁，更重要的是不需要设计者修改 `Calculator` 类中的代码，用户便可以增加新的运算符，实现了一个可扩展的通用计算器框架设计。