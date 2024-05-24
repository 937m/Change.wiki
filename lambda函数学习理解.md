lambda函数
语法定义：[capture] (parameters) mutable ->return-type {statement}

[capture] ：捕捉列表。捕捉列表总是作为lambda的开始，即出现于lambda的开始处。它是lambda的引出符（即开始标志）。编译器可以根据该“标志”来作出判断出该函数是否为lambda函数。同时“捕捉列表”能够捕捉上下文中的变量以作为lambda函数使用。

(parameters)：参数列表。和C/C++中的普通函数参数意义一样。该部分是可选的，意味着如果我们不需要进行参数传递时，可以连同括号“（）”一起省略掉。

mutable：该关键字为一个修饰符。在默认的情况下，lambda函数总是返回一个const，而当我们在参数列表后面注明了“mutable”关键字之后，则可以取消其常量性质。若在lambda中使用了mutable修饰符，则“参数列表”是不可省略掉的（即使是参数为空）。

->return-type： 函数的返回值类型。和C/C++中的普通函数返回值类型的性质一样。主要目的是用来追踪lambda函数（有返回值情况下）的返回类型。若lambda函数不需要返回值，则可以直接将这部分省略掉。

{statement}：函数体。在该函数体中，除了可以使用参数列表中的变量外，还可以使用所有捕获到的变量（即[capture] 中的变量）

![image](https://github.com/937m/Change/assets/91318072/0eaa4b00-fe35-4545-87b0-3f921ad82182)

（1）[var] 表示值传递方式捕捉变量var。
（2）[=] 表示值传递方式捕捉所有父作用域的变量（包括this指针）。
（3）[&var] 表示引用传递捕捉变量var。
（4）[&] 表示引用传递捕捉所有父作用域的变量（包括this指针）。

lambda函数的使用：
#include <iostream>
#include <string>
#include <stdio.h>
using namespace std;
int main()
{
   int a = 6;
   int b = 8;
   auto sum = [](int a,int b) ->int{return a + b;};
   printf("sum[%d]\n",sum(a,b));
   return 0;
}

//打印结果：sum[14]


![image](https://github.com/937m/Change/assets/91318072/886912c3-82fe-4de7-9ad4-63e81c6ff1ad)
![image](https://github.com/937m/Change/assets/91318072/724408dc-739a-4212-a4a4-1cb0c7d49c38)


链接：
https://zhuanlan.zhihu.com/p/384314474
