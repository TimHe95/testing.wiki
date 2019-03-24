# 1.阅读论文x2

## Redundant Loads: A Software Inefficiency Indicator  
* **会议：ICSE 2019**  
* **作者**：威廉玛丽的[刘旭组](http://www.cs.wm.edu/~xl10/) 这位老师发的会议主要集中在“计算机体系结构/并行与分布计算/存储系统”领域的A会里面  

### Motivation  
软件性能问题很严重，为了解决性能问题，编译器优化可以帮助开发者找到并优化一些低效代码，但只能局限于静态分析出的低效代码；profile方法可以找到耗时最久的代码但无法判别其是“fruitful”（我感觉这个词比lushan的“consume”要好）还是“waste”；Whole-program fine-grained monitoring的方法（通过动态监测程序对内存的读写模式来识别是否存在低效情况）可以解决上述两种方法解决不了的问题。然而当前Whole-program ﬁne-grained monitoring的研究工作只能解决下面这几种问题：  
* symbolic equivalence  
* dead memory stores（e.g. 对某个变量写了一个数据后还没读过又写了另一个数据）  
* operations writing same values to target registers or memory locations（e.g. 总是把同样的一个结果赋值给某个变量）  
**却忽略了一种情况**：  

```c++
// 修复前
while (t < threshold) {
    t = 0;
    for(i = 0; i < N; i++)
        t += A[i] + B[i] * delta; // 低效的代码段，A[i]和B[i]被反复读取，然后被计算 N*m次。其中m是while循环的次数
    delta -= 0.1 * t;
```

```c++
// 修复后
for (i = 0; i < N; i++)
{
    a += A[i];
    b += B[i];  // A[i],B[i]只会被读取N次，也只会被计算N次
}
while (t < threshold) {
    t = a + b * delta;
    delta -= 0.1 * t;
}
```
在这类情况中，某个变量只是被读取了多次（正如如论文题目“Redundant Loads”），那么是否被读取了多次就真的如上面这个例子一样，意味着代码就是低效了呢？作者就假设是这样的，因为读取变量就意味着要进一步进行计算，读的太频繁很有可能就是计算得复杂度过高，实际上，作者也举了更多的例子证明这一点：  
> It is easy to imagine how redundant loads happen: repeatedly accessing immutable data structures or algorithms employing memoization. It is equally easy to see how inefficient code sequences show up as redundant loads: **_missed inlining_** appears as repeatedly loading the same values in a callee, **_imperfect alias information_** shows up as loading the same values from the same location via two different pointers, **_redundant computations_** show up as the same computations being performed by loading unchanged values, **algorithmic defects**, e.g., **_frequent linear searches_** or **_hash collisions_**, also appear as repeatedly loading unchanged values from the same locations.

### Solution  

动态监测程序运行过程中的redundant loads现象即可。其中，redundant load有两个小类分别是：  
* Temporal Load Redundancy：如上例子中所示，两个load操作L1和L2，读取了同一个变量A的值，读到的值V1和V2是相等的。  
* Spatial Load Redundancy：两个load操作L1和L2，读取了同一个类的实例A不同成员的值，读到的值V1和V2是相等的。（e.g. 挨个读取稀疏矩阵的每个值）  
然后统计Redundancy Fraction（即bytes_redundantly_loaded/total_bytes_loaded_in_the_entire_execution）。然后通过实验来验证假设“Large redundancy fraction in the execution profile of a program is a symptom of some kind of software inefficiency.”是否正确。

### 实验结果
* 实验对象是大量的CPU benchmark程序  
* 新发现了14个性能bug，bug的分类就是上面那大段引用文字里粗斜体的几个  
* 修复这几个bug均使得整个程序得到 10%～900%不等的提升（多数提升在10%～50%之间）  

## View-Centric Performance Optimization for Database-Backed Web Applications  
* **会议：ICSE 2019**  
* **作者**：Shan Lu组  

### Motivation  
网页的page-load time很重要，一个网页的加载可以看作网页中每个元素的加载，每个元素的加载都涉及到全栈的操作（前端-后端-数据库）。现有的工作主要致力于研究“栈”某一层（如数据库、前端js）的性能，而少关注于全栈的性能。为什么全栈的性能很重要呢？因为用户在访问网页的时候想知道到底是网页中的拿个元素加载最慢，开发者在开发软件的时候也想知道拿个元素拖了整个页面的后腿。这样可以帮助开发者更好的在开发过程中权衡好功能和性能的trade-off。

想要帮助开发者做好这件事，作者认为应从两个方面着手：  
* Understanding the performance cost behind every rendered web-page element 这一点比较好理解，就是如何分析出加载一个html元素所需要的时间。  
* Exploring the performance-functionality trade-offs among different web-page designs 这一点意思是说：当前对于软件性能提升的工作主要集中于“性能bug”（即修复后不会对功能产生不利影响），但没有关注到那些需要牺牲一定功能才能提升性能的优化（比如一个很耗资源但没太大用处的功能应该被删掉）。ShanLu在之前调研ORM类软件性能bug的文章中指出“1/4的用户所报的软件性能问题最终的修复结果都是对软件功能进行了调整（或删除功能，或改变功能）”--实际上就是说这1/4性能bug的本质是开发者做出的、不好的、功能与性能的trade-off。所以作者认为在开发人员开发软件的过程中，如果能直观的展示一些这样的trade-off，就或许可以在开发时避免未来发生性能bug。

### Solution  
![](https://s3-ap-northeast-1.amazonaws.com/haochenhe-public/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2019-03-24+%E4%B8%8B%E5%8D%887.32.31.png)
此图上半部分Panorama Estimator，是通过静态+动态的方法分析网页中的每个标签的复杂度，分析的方法不复杂，静态分析是分析复杂度（如On2或者On3），动态分析是用测试样例测试出具体的耗时。  
此图下半部分Panorama Optimizer是用于给开发者一些trade-off选项（如图的Option1～Option3），如：  
(1) change the manner of content rendering (i.e., pagination or asynchronous loading)  
(2) change the accuracy of the rendered contents (i.e., approximation)  
(3) remove certain web-page contents from rendered contents.  
此图的左边就是开发者的开发界面，包括了很多html页面元素  

### 实验结果  
这篇文章的实验最重要的部分是要验证他提出的这些trade-off是对开发者有帮助的。因此实验的方法就是作者把工具找到的12个软件的功能149个trade-off发给开发者，然他们来评价。首先这149个trade-off对网页的加载可以带来平均4.9倍的性能提升，其次是开发者们都认为展示这些trade-off不会有任何不留影响，且部分还认为这些trade-off的展示是十分有意义的。

# 2.统计我调研的bug的时间相关的信息：  
例如一个bug是软件在执行功能A并且配置B的情况下发生的。那么我们记录下面这些时间：  
* **时间点一**：功能A和配置B初次被引入到该软件的时间  
* **时间点二**：该bug被引入的时间（最精确的方法是通过复现bug找到最早出现该bug的版本，次精确的方法是从对话中找线索比如他们会提到是在某某某功能引入后出现的bug，最粗糙也是最快度的方法是通过用户报的bug版本找到对应版本的发布时间）  
* **时间点三**：该bug被暴露的时间（bug report的时间）  
* **时间点四**：该bug被修复的时间  
现在已经完成了mysql的bug的统计，时间点一和时间点二的统计比较耗时

这周又加几个mysql的bug

# 乌洪军这周在看下周汇报的paper和准备下周复试，下周一专业课，下周二面试，下周四还有个专业调剂面试。

# 3. 修改开题报告