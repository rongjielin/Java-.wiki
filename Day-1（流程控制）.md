# 复合语句
### [Compound.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC4%E7%AB%A0/Compound.java)
这里的有两个复合语句：
1. int x=20；{...}
2. boolean b; {...}

在使用复合语句要注意，复合语句为局部变量创建了一个作用域，该作用域为程序的一部分，在该作用域中某个变量被创建并能够被使用。如果在某个变量的作用域外使用该变量，则会发生错误，即，上述代码中，如在复合语句外使用变量y，z，b将会出现错误，而变量x可以在整个方法中使用。

# 条件语句
> 可根据不同的条件执行不同的语句

### if 条件语句
 if条件语句用于告诉程序在某个条件成立的情况下执行某段语句，而在另一种情况下执行另外的语句。
<p>使用if条件语句，可选择是否要执行紧跟在条件之后的哪个语句。关键字if之后是作为条件的“布尔表达式”，如果该表达式返回的结果为true，则执行其后的语句；若为false，则不执行if条件之后的语句。if条件语句可分为简单的if条件语句，也可为if...else语句和if...else if多分支语句.
<p>简单的if条件语句

`if(布尔表达式){ 语句序列 }`
<p>布尔表达式：必要参数，表示它最后返回的结果必须是一个布尔值。它可以是一个单纯的布尔变量或常量，也可以是使用关系或布尔运算符的表达式
<p>语句序列：可选参数，可是一条或多条，当表达式的值为true时执行这些语句。若语句序列中仅有一条语句，则可省略条件语句中的{}；

[Getif.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC4%E7%AB%A0/Getif.java)

### if...else 条件语句
> 条件语句中最常用的一种形式，它会针对某种条件有选择地作出处理。通常表现为“如果满足某种条件，就进行某种处理，否则就进行另一种处理”
<p>语法如下:

`if(表达式){若干语句}else{若干语句}`
<p>表达式必须是boolean型，如表达式的值为true，则执行紧跟if语句的复合语句；如为false，则执行else后面的复合语句。
<p>同简单的if条件语句一样，如果if..else语句的语句序列中只有一条语句，则可以省略该语句序列外面的{}。有时为了编程需要，else或if后面的{}中可以没有语句

[Getifelse.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC4%E7%AB%A0/Getifelse.java), 在主方法中定义变量，并通过使用if...else语句判断变量的值来决定输出结果.
#### 三元运算符
对于if..else语句可以使用三元运算符对语句进行简化，如：

`if(a>0) b=a else b=-a`
<p>可以简写为

`b=a>0?a:-a;`
<p>上面的代码为求绝对值的语句，如a>0，就把a的值赋值给变量b，否则将-a赋值给变量b。也就是'?'前面的表达式为真，则将问好与冒号之间的表达式的计算结果赋值给变量b，否则将冒号后面的表达式的计算结果赋值给变量b。使用三元运算符的好处是可以使代码简洁，并且有一个返回值。

### if...else if多分支语句
通常表现为，如果满足某种条件就进行某种处理，否则如果满足另一种条件则执行另一种处理

`if(条件表达式1){语句序列1} else if(条件表达式2){语句序列2}....else if(表达式n){语句序列n}`
<p>条件表达式1~n：必要参数，可以由多个表达式组成，但最后返回的结果一定要为boolean类型。
<p>语句序列：可以是一条或多条语句，当条件表达式1的值为true时，执行语句序列1；当条件表达式2的值为true时，执行语句序列2，以此类推。当省略任意一组语句序列时，可保留其外面的{}，也可将其替代为；。

[GetTerm.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC4%E7%AB%A0/GetTerm.java)
<p>在上面的例子中，x为20，所以条件1为假，程序向下执行判断下面的条件，条件2为真，所以执行条件x>10后面的程序块中的语句，输出"a的值大于10，但小于30"，然后退出if语句。

### switch多分支语句
`switch(表达式){ case 常量值1；语句块1  [break;]  ...  case 常量值n；  语句块n  [break;] default;  语句块n+1;[break;]}`
<p>switch语句中表达式的值必须是整型、字符型或字符串类型，常量值1~n必须也是整型、字符型或字符串类型。switch语句首先计算表达式的值，如果表达式的值和某个case后面的变量值相同，则执行该case语句后的若干个语句直到遇见break语句。此时如若该case语句中没有break语句·将继续执行后面case中的若干个语句，直到遇见break。若没有一个常量的值与表达式的值相同，则执行default后面的语句。default语句为可选的，如若不存在，且switch语句中表达式的值不与任何case的常量值相同，switch不做任何处理。

同一个switch语句，case的常量值必须互不相同

[GetSwitch.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC4%E7%AB%A0/GetSwitch.java)
<p>在switch语句中，case语句后常量表达式的值可以为证书，但绝不可以是实数，例如：case 1.1;

# 循环语句
> 循环语句就是在满足一定条件的情况下反复执行某一个操作。在java中提供了3中常用的循环语句，分别是while循环语句、do...while循环语句和for循环语句

`while(条件表达式){执行语句}`
<p>当条件表达式的返回值为真时，执行{}中的的语句，执行完其中的语句后，重新判断条件表达式的返回值，直到表达式返回的结果为假时，退出循环。while循环语句的执行过程如下：
[GetSum.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC4%E7%AB%A0/GetSum.java)

### do...while循环语句
> 与while循环语句类似，他们之间的区别是while语句为先判断条件是否成立在执行循环体，而do...while循环语句则限制性一次循环后，在判断条件是否成立。也就是说do...while循环语句中{}中的程序段至少要被执行一次

`do{执行语句} while{条件表达式}`
<p>do...while语句与while语句的一个明显区别是，do....while语句在结尾处多了个分号。根据do...while循环语句的语法特点总结出的do...while循环语句的执法过程

[Cycle.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC4%E7%AB%A0/Cycle.java)

### for循环语句
> for循环是java程序设计中最有用的循环语句之一。一个for循环可以用来重复执行某条语句，直到某个条件得到满足。在java5以后新增了foreach语法。
#### for语句

`for(表达式1；表达式2；表达式3){语句序列}`
<p>表达式1：初始化表达式，负责完成变量的初始化
<p>表达式2：循环条件表达式，值为boolean型的表达式，指定循环条件
<p>表达式3：循环后操作表达式，负责修整变量，改变循环条件
<p>在执行for循环时，首先执行表达式1，完成某一变量的初始化工作；下一步判断表达式2的值，若表达式2的值为true，则进入循环体；在执行完循环体后紧接着计算表达式3，这部分通常是增加或减少循环控制量的一个表达式。这样一轮循环就结束了。第二轮循环从计算表达式2开始，若表达式2返回true，则继续循环，否则跳出整个for语句。

[Circulate.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC4%E7%AB%A0/Circulate.java)

#### foreach语句
> 是for语句的特殊简化版，不能完全取代for语句，但任何foreach语句都可以改写为for语句版本。

`for(元素变量x：遍历对象obj){ 引用了x的java语句}`

foreach语句中的元素变量x，不必对其进行初始化,例子如下：

[Repetition.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC4%E7%AB%A0/Repetition.java)

# 实践与练习
判断偶或奇

[Exe1.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC4%E7%AB%A0/Exe1.java)

[Exe101.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC4%E7%AB%A0/Exe101.java)

while循环语句求:1 1/2! 1/3! ... 1/20!之和

[Exe03.java](https://github.com/rongjielin/Java-/blob/master/第4章/Exe03.java)
