# String类
> 在java语言中字符串必须包含在一对双引号之内

声明字符串变量必须经过初始化才能使用，否则编译器会报出“变量未被初始化错误”

字符串常见构造方法：

1. **String(char a[])** 方法--用一个字符数组a创建String对象

`char a[]={'g','o','o','d'}; String s =new String(a)` = `String s =new String("good")` 

2. **String(char a[], int offset, int length)** --提取字符组a中的一部分创建一个字符串对象。参数offset表示开始截取字符串的位置，length表示截取字符串的长度。

`char a[]={'s','t','u','d','e','n','t'}; String s = new String(a,2,4);` = `String s =new String("uden");`

3. **String(char[] value)** --该构造法可分配一个新的String对象，使其表示字符数组参数中所有元素连接的结果

`char a[]={'s','t','u','d','e','n','t'}; String s = new String(a);` = `String s =new String("studen");`

除了以上几种使用String类的构造方法来创建字符串变量外，还可以通过字符串常量的引用赋值给一个字符串变量

# 连接字符串
> 对于已声明的字符串，可以对其进行相应的操作。连接字符串就是字符操作中较简单的一种。可以对多个字符串进行连接，也可使字符串与其他数据类型进行连接。

### 连接多个字符串
<p>使用+运算符可实现连接多个字符串功能，+运算符可连接多个运算符并产生一个String对象

在主方法中创建String型变量，并将字符变量连接的结果输出：

[Join.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/Join.java)
<p>Java中一句相连的字符串不能分开在两行中写

### 连接其他数据类型
> 字符串也可同其他基本数据类型进行连接。如果将字符串同这些数据类型数据进行连接，会将这些数据直接转换成字符串
<p>在主方法中创建数据型变量，实现将字符串与整形、浮点型变量相连的结果输出：

[Link.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/Link.java)
<p>本例子实现的是将字符串常量与整型变量booktime和浮点型变量practice相连后的结果输出。在这里的booktime和practice都不是字符串，当他们与字符串相连时会自动调用toString()方法，将其转换成字符串形式，然后参与连接。

# 获取字符串信息
> 字符串作为对象，可通过相应方法获取字符串的有效信息，如获取某字符串的长度、某索引位置的字符等。

### 获取字符串长度
> 使用String类的`length()`方法可获取声明的字符串对象的长度，如： `str.length();` , 其中，str为字符串对象

获取字符串长度，实例代码： `String str="We are students"; int size=str.length(); `
<p>上段代码是将字符串str的长度赋值给int型变量size，此时变量size的值为15，这表示`length()`方法返回的字符串的长度包括字符串中的空格。

### 字符串查找
String类提供了两种查找字符串的方法，即`indexOf()`和`lastIndexOf()`方法。这两种方法都允许在字符串中搜索指定条件的字符或字符串。`indexOf()`方法返回的是搜索的字符或字符串首次出现的位置，`lastIndexOf()`方法返回的是搜索的字符或字符串最后一次出现的位置。

(1) `indexOf(String s)`

该方法用于返回参数字符串s在指定字符串中首次出现的索引位置。当调用字符串的`indexOf()`方法时，会从当前字符串的开始位置搜索s的位置；如果没有检索到字符串s，该方法的返回值是-1。 语法: `str.indexOf(substr)`

str：任意字符串对象
substr：要搜索的字符串

(2)`lastIndexOf(String str)`

该方法用于返回指定字符串最后一次出现的索引位置。当调用字符串的`lastIndexOf()`方法时，会从当前字符串的开始位置检索参数字符串str，并将最后一次chuxianstr的索引位置返回。如果没有检索到字符串str，该方法返回-1。 语法：`str.lastIndexOf(substr)`

str：任意字符串对象
substr：要搜索的字符串

如果`lastIndexOf()`方法中的参数是空字符串""（注意没有空格），则返回的结果与调用该字符串`length()`方法的返回结果相同。

在主方法中创建String对象，使用`lastIndexOf()`方法查看字符串str中空字符的位置，然后输入字符串的长度，看他们是否相同：

[Text.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/Text.java)

### 获取指定索引位置的字符

使用`charAt()`方法可以将指定索引处的字符返回，语法： `str.charAt(int index)`
<p>str：任意字符串
<p>index: 整型值，用于指定要返回字符的下标。

在主方法中创建String对象，使用`charAt()`方法查看字符串str中索引位置是5的字符：

[Ref.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/Ref.java)

# 字符串操作 (Day3)