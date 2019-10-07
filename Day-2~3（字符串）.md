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
> String类中包含了许多方法，允许程序员对字符串进行操作来满足实际编程中的需要。

### 获取子字符串
通过String类的`substring()`方法可对字符串进行截取。这些方法的共同点就是都利用字符串的下标进行截取，且应明确字符串下标是从0开始的。

`substring()`方法被两种不同的方法重载，来满足不同的需要。

1. `substring(int beginIndex)` --该方法返回的是从指定的索引位置开始截取直到该字符串结尾的子串

语法： `substring(int beginindex)`

beginindex指定从某一索引处开始截取字符串。
实例：[Subsinb.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/Subsinb.java)

2. `substring(int beginIndex, int endIndex)` --该方法返回的是从字符串某一索引位置开始截取至某一索引位置结束的子串。

语法：`substring(int beginindex, int endindex)`

beginIndex:开始截取子字符串的索引位置。  endIndex:子字符串在整个字符串中的结束位置。  实例： [Subs.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/Subs.java)

### 去除空格
`trim()`方法返回字符串的副本，忽略前导空格和尾部空格。

语法：  `str.trim()` ,其中str为任意字符串对象

例子： [blak.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/Blak.java)

### 字符串替换
> `replace()`方法可实现将指定的字符或字符串替换成新的字符或字符串

语法： `str.replace(char oldChar, char newChar)`

oldChar: 要替换的字符或字符串

newChar：用于替换原来的字符串的内容

`replace()`方法返回的结果是一个新的字符串。如果字符串oldChar没有出现在该对象表达式中的字符串序列中，则将原字符串返回。

例子： [NewStr.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/NewStr.java)

**！！！**  如果要替换的字符oldChar在字符串中重复出现多次，`replace()`方法会将所有oldChar全部替换成newChar。

### 判断字符串的开始与结尾
`startsWith()`方法与`endWith()`方法分别用于判断字符串是否以指定的内容开始或结束。这两个办法的返回值都为boolean类型。

* `startsWith()`方法 --用于判断当前字符串对象的前缀是否是参数指定的字符串。

语法：str.startsWith(String prefix)   其中prefix是指作为前缀的字符

* `endWith()`方法 --用于判断当前字符串是否是以给定的子字符串结束

语法：str.endsWith(String suffix)     其中suffix是指作为后缀的字符串

例子： [StartOrEnd.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/StartOrEnd.java)

### 判断字符串是否相等
对字符串对象进行比较不能简单地使用比较运算符==，因为比较运算符比较的是两个字符串的地址是否相同。即使两个字符串的内容相同，两个对象的内存地址也是不同的，使用比较运算符任然会返回false

* `equals()`方法-- 如果两个字符串具有相同的字符和长度，则使用`equals()`方法进行比较时，返回true。

语法： `str.equals(String otherstr)`    其中str、otherstr是参加比较的两个字符串对象。

* `equalsIgnoreCase()`方法-- 使用`equals()`方法对字符串进行比较时是区分大小写的，而使用`equalsIgnoreCase()`方法是在忽略了大小写的情况下比较两个字符串是否相等，返回结果认为boolean类型

语法： `str.equalsIgnoreCase(String otherstr)`   其中str、otherstr是参加比较的两个字符串对象


例子：  [Opinion.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/Opinion.java)

### 按字典顺序比较两个字符串
`compareTO()`方法为按字典顺序比较两个字符串，该比较给予字符串中各个字符的Unicode值，按字典顺序将此String对象表示的字符序列与参数字符串所表示的字符序列进行比较。如果按紫点顺序此String对象位于参数字符串之前，则比较结果为一个负整数；如果按紫点顺序此String对象位于参数字符串之后，则比较结果为一个正整数；如果这两个字符串相等，则结果为0。

语法： `str.compareTO(String otherstr)`        其中str、otherstr是参加比较的两个字符串对象

`compareTO()`方法只有在equals(Object)方法返回true时才返回0.

例子： [Wordbook.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/Wordbook.java)

### 字母大小写转换
> 字符串的`toLowerCase()`方法可将字符串中的所有字符从大写字母改写为小写字母，而`toUpperCase()`方法可将字符串中的小写子母改写为大写字母。

1. `toLowerCase()`方法   语法：str.toLowerCase()

2.`toUpperCase()`方法    语法：str.toUpperCase()

例子：[UpandLower.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/UpandLower.java)

### 字符串分割
> 使用`split()`方法可以使字符串按指定的分割字符或字符串对内容进行分割，并将分割后的结果存放在字符串数组中。

`split()`方法提供了一下两种重载形式

1. `split(String sign)`    该方法可根据给定的分割符对字符串进行拆分。   

语法： `str.split(String sign)`  其中sign为分割字符串的分割符，也可以使用正则表达式。

2. `split(String sign,int limit)`  该方法可根据给定的分割符对字符串进行拆分，并限定拆分的次数。

语法： `str.split(String sign,int limit)`  

sign为分割字符串的分割符，也可以使用正则表达式。

limit限制的分割次数

例子：[Division.java](https://github.com/rongjielin/Java-/blob/master/%E7%AC%AC5%E7%AB%A0/Division.java)