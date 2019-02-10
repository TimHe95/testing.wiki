# **Automatic Patch Generation Learned from Human-Written Patches**
**ICSE 13**

* 本文的主题是patch生成。故事背景是patch生成有助于减少manual effort

* 已有的一些Patch生成的方法中，做的最好的是基于程序变异生成patch[^1]。就是不断地通过变异生成可能的patch，直到通过所有的testcase。这个人做的缺点是，变异太具随机性，可能patch都pass了，但是没有意义。所以作者在本文中，通过patch语义理解，总结pattern，使得patch的生成随机性降低，更加接近于人写的patch。

* 于是作者们调研了60000多个patch(Apache log4j, Rhino, AspectJ)，总结出patch pattern（**有约20000个patch落在这8个类里**）：

  | Fix Patterns  | example  |
  |---------------|----------|
  | Altering method parameters | `obj.method(v1,v2) → obj.method(v1,v3)` |
  | Calling another method with the same parameters | `obj.method1(param) → obj.method2(param)` |
  | Calling another overloaded method with one more parameter | `obj.method(v1) → obj.method(v1,v2)` |
  | Changing a branch condition | `if(a == b) → if(a == b && c != 0)` |
  | Adding a null checker | `Type obj; → Type obj = new Type()` |
  | Initializing an object | `obj.m1() → if(obj!=null){obj.m1()}` |
  | Adding an array bound checker | 同上 |
  | Adding a class-cast checker | 同上 |

* 生成的方法使用基因算法，fitness-function就是能pass测试样例，pass不了的变异会被淘汰。后面的内容就是program repair方面的了，与我不太相关。

> **想法**
我看这篇文章其实就是因为正好hit了我之前想的那个patch语义提取，patch语义提取放在本文这个故事中还是比较好的，可以直到patch的生成策略，使其更加像人写的，更可能真正修复程序。不过作者总结的这些pattern很初级，因为他要生成的patch都很初级，所以可能不需要分析复杂的patch。因此分析patch的语义依然是值得思考的事情，不过还是缺少一个故事。

[^1]: A systematic study of automated program repair: Fixing 55 out of 105 bugs for $8 each

# **Understanding Database Performance Inefficiencies in Real-world Web Applications**
**CIKM 17(B会 Shan Lu)**

* 背景：现在很多的web应用都采用ORM框架来和数据库进行交互，这种框架让程序员不用在程序里处理数据库query，而是像操作对象一样操作数据库数据，由ORM框架来将对象再处理成query。但是处理的性能好不好没有人知道，因此作者对这件事进行了调研。找了**27个**用ORM框架的web软件(电商、论坛、合作平台)

  * 总结来说就是：ORM将：
    * 数据库表映射到类
    * 将记录映射到对象
    * 将字段映射到对象属性
    * 类方法用于执行表级别的操作
    * 实例方法用于执行对单条记录的操作

* 上面说的处理过程其实就是把用户API‘翻译’成sqlQuery的过程。作者发现，**这个过程，经常会翻译出低效的query。**

* 于是作者对低效的query进行了调研，并对每种低效的情况进行了改进（静态ast分析 + 源码修改），然后测试对比优化效果：

1. 很多query都有公共的子表达式例如：
```sql
Q1: select projects.* from projects where projects.parent_id=? and (projects.status<>9) ordered by projects.id asc
Q2: select projects.* from projects where projects.parent_id=? and (projects.status<>9) and (project.lft>? and projects.rgt<?) ordered by projects.id asc
```
  第二句只增加了一个条件，那么由其他条件构成得到的筛选结果就可以通过cache来节省查询时间。实验表明这一操作使得上面两条语句执行时间快了67%

2. 有些query的结果只其他query的输入，也就是ORM框架将sql的子查询拆成了两个查询：
```sql
Q1: m = SELECT * FROM members WHERE group_id = 1; 
Q2: SELECT * FROM issues WHERE creator_id IN (m.id) AND is_public = 1;
```
  那么通过合并两句query，可以大大节省网络开销。因为对于ORM框架来说，多一次查询意味着多很多事情。实验表明优化使得快了62.3%

3. ‘翻译’出的query获取了过多的colum，其中63%并没被程序员用到。那么只需静态识别程序员用了表的哪几列，不要每次都`select *`就好了

......

* 作者提出的这些优化reduce database query time (up to **91%**) and the webpage response time (up to **98%**).
> **想法**
这篇文章的工作是对前人工作的改进：**[ICSE14]Detecting performance anti-patterns for applications developed using object-relational mapping.**。前人只提出了2种低效的pattern，而本文提了9种。本文所研究的软件也多很多。此外，文中提到的各种优化方法也是前人在其他文章中有所提及的，没有太新的东西。文章特点：图多、数据多、效果好、工业接轨。


# **Early Detection of Conﬁguration Errors to Reduce Failure Damage**
**OSDI 16**
这篇文章以前组会的时候讲过，现在再看一遍感觉定位更明确了：

配置故障可以按合法配置错和非法配置错分类。非法配置错主要是由于用户造成的，如语法错、文件错等等。合法配置错是由于开发者设计实现造成的，更像是bug。

1. 非法配置：那么对于非法配置错的诊断可以通过静态的约束提取、配置项类型推断、拼写检查、大数据学习等方法使得配置项可以按照开发者的意图被正确地读入程序并产生开发者想要的影响。

2. 合法配置：合法配置错则可以将配置项完全看成是普通的程序变量，在程序运行中由于软件设计实现的bug引发的故障，表面上看是配置问题，实则是程序bug，因此大部分的配置相关的故障最终还用通过修改代码修复的。

这篇文章的位置就是**对于非法配置**的进一步检测，作者提出前人的约束提取、配置项类型推断、拼写检查、大数据学习等方法都有各种局限性，他提出一种方法比前人方法更general--模拟执行。也就是在程序启动的时候（对应Early Detection），模拟实际的程序对**所有**配置项的使用(只模拟系统调用)。模拟时，会自动补全其他的必要变量，并通过一种简单的方法保证不会影响源程序的正常运行。

由yutingting在ESEM16，性能配置bug绝大部分都属于合法配置故障，无法通过这种方法诊断。所以我就思考，在性能领域，是否有必要对配置性能bug和非配置性能bug进行分类讨论。所以我认为复现性能bug最终就是落在基于性能生成测试样例上面。

# **复现bug**
复现bug #mysql44723，按照论坛上的操作步骤做了，没复现出来，在找原因。这个bug给的描述比较清晰，按理说应该没问题。虽然还没复现出来，但是我发现这个配置相关的性能问题并不像上周读的那篇用Metamorphic testing方法说的那样简单，这篇里面简单地认为负载大速度就慢，举个简单的列子，合并两个列表，耗时关于列表长度的函数**并不是单调的**，那么就不能那么简单用Metamorphic testing方法了，我觉得应该要用别的方法。这周组会王腾报告的几篇文章，其实就提供了一种思路，第一种就是建模，只不过他们是为了找最优，我是为了找其中的反常点。所谓的反常点，也许就是触发性能bug的一个特定的输入，比如#mysql44723中的就是当一个变量分别为9和11时性能差异巨大；也许是另一个什么东西。找到了反常点，也就得到了测试样例需要满足的条件，也就是复现了bug。