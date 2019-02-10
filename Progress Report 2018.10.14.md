# **Hytrace: A Hybrid Approach to Performance Bug Diagnosis in Production Cloud Infrastructures** #
## **TPDS‘18**（A类期刊） ##
## 作者：Ting Dai, Daniel Dean, Peipei Wang, [**Xiaohui Gu**](https://www.csc2.ncsu.edu/faculty/xgu/), **Shan Lu** ##
### 一作、三作是顾晓晖的学生，他们组叫DANCER，[研究领域也是性能故障诊断相关](http://dance.csc.ncsu.edu/publications.htm) ###

本文做的就是性能故障诊断，motivation比较简单-当前性能故障诊断方法分为静态pattern匹配法和动态profile检测法。但前一种方法能找到的pattern一定不完全，存在大量漏报。后一种方法额外负载高，误报和漏报都比较高。从试验结果上看，本文主要解决的是上述“静态、动态方法漏报都比较高”这一问题。

solution：静态+动态。先用静态方法牺牲准确性、确保完全性地对源码进行诊断，然后用低开销的动态方法对profile结果进行高准确性、较高完全性的分析从而进行诊断。最后取两个诊断结果（故障函数）的交集。

> 这个solution没有什么太大的心意，尤其是他动态的部分，和PerfScope: Practical online server performance bug inference in production cloud computing infrastructures. In SOCC, 2014做的事情一样（也是他们组的论文）。但是静态的部分，他通过读现实bug的patch，总结了一些更粗粒度的bug的代码pattern，用于诊断性能故障。我觉得比较有创新。但总体只是在准确率和完整性的balance上做文章。

代码pattern如下：
1.函数调用中有常量参数
2.函数调用中有null参数
3.使用不安全的api如atol和fopen
4.循环的终止条件是固定的，如while(1)
5.if结构中，满足某个条件的输入没有被处理，如只有if(i>0)而没有else或者i<0。

看上去非常普通且general的pattern，居然可以在作者复现出的14个bug中都至少有一个出现。虽然也会导致非常多的误报，但是作者说可以用动态方法去除这些误报。下图为具体结果。FP下面的数字就是误报的个数，可以看到静态方法里有很多的误报。

![__TPDS_18_A__Hytrace-_A_Hybrid_Approach_to_Performance_Bug_Diagnosis_in_Production_Cloud_Infrastructures.png](https://bitbucket.org/repo/4pABL9j/images/1977204581-__TPDS_18_A__Hytrace-_A_Hybrid_Approach_to_Performance_Bug_Diagnosis_in_Production_Cloud_Infrastructures.png)

# **PCatch: Automatically Detecting Performance Cascading Bugs in Cloud Systems** #
## **EuroSys18** ##

*NUDT*:

* Jiaxin Li （Jiaxin Li 在 University of Chicago联培时完成的文章）
* Yiming Zhang
* **Xicheng Lu**, **Dongsheng Li**

*University of Chicago*:

* Yuxi Chen, Haopeng Liu, **Shan Lu**（ShanLu组）
* Haryadi S. Gunawi

*North Carolina State University*:

* **Xiaohui Gu**

文章主要解决的是分布式软件中（HDFS、HBase、Cassendra、Mapreduce），出现的一类bug -- Cascading bug。如下面的例子：其中一个节点有3个线程正在运行，线程a在持有锁1、锁2的情况下进行了一个大文件的io，此时，在等待锁2、持有锁3的进程b也因此等待。而线程c是定期发送节点heartbeat的线程，因为等锁3受到线程b的牵连。这导致没有及时发出hearbeat，从而导致jobTracker认为此节点已死，进而重新把这个节点在做的task分给一个新的节点做一遍，导致了全局速度的缓慢。

想要检测并诊断这类bug有三个挑战：1.一般都需要特定的且比较大的负载，如例子中大文件的io。2.即使有了这样的负载也无法保证每次都100%可以复现，因为资源竞争有timing的因素。3.即使复现成功能检测到全局的slowdown，想溯源rootcause在哪里也很难，因为有竞争关系的传递需要分析（如例子中）。这三个挑战表明，通过软件测试的方法检测这种类型的bug是很难的。

作者给出的方法：作者首先假设所有的这种bug，都有一个把局部slowdown转化成全局slowdown的程序点。比如上例子中的heartbeat。这样的程序点作者成为“sink”，它们格外重要，不能被竞争等因素耽误，否则将造成巨大的性能下降。同时，局部slowdonw一定有一个诱发点，比如例子中大文件的io，本文中认为局部slowdown全都由loop引发，而且是那些“负载敏感”的loop。那么如果存在一个Cascading bug，那么一定是“sink”和局部slowdown中间有一条“chain”，比如例子中的b等a，c等b构成的“chain”。

基于上述假设，作者做的事情就是--“sink”是开发者指定的，比如发送hearbeat的程序点。然后通过动态程序分析、Causal relationship analysis，构建“chains”，找到所有可到达的loops（即可影响到该sink的局部slowdown）。然后，因为作者研究的是Cascading bug，一定是属于不同“job”（即mapreduce的job）的线程相互影响引发的bug，所以要过滤掉sink和loops属于同一job的情况，比如说上例中hearbeat和大文件io是属于不同的job。此时仍然会剩下很多loops作为candidate。所以最后，需要确定这个loop是不是“负载敏感”的loop。方法为动态分析法：用**小负载**进行测试，看循环迭代次数是否和负载可能相关，同时也看迭代次数是否为常量。然后看每次迭代是不是用时很久，作者定义用时久为有io操作。如果既负载相关又有io操作，则这个loop最终被认定为一个Cascading bug的root cause。（它读大文件不是错，错在不该拿着别人焦急等待的锁读大文件。）

上述solution有两个优势：1.只用了小负载进行测试，避免了构建特定大负载所需要的manual effort以及庞大的测试时间。2.避免了无法保证每次都100%可以复现这一问题。

试验：8个作者已知的Cascading bug（HDFS、HBase、Cassendra、Mapreduce），运行作者的工具，全部找到8个bug的rootcauses。同时，因为工具对每个bug会产生多个loops，那么除了这个bug对应的那个loop，其他的loops是不是也是“潜在的Cascading bug”呢？作者进行了验证，工具的确发现了新的bug，发现的18个新bug中，有11个误报，剩下的7个中有6已经在最新版代码中被修复--证明的确是bug。所有的误报都来源于分析loop是否为“负载敏感”的loop时的不准确。

> 上述 8个report中的 + 7个新发现的 bug，作者都进行了复现，复现时的难点有两个：1.timing问题，作者需要仔细调整负载以引发特定的竞争关系。2.就是触发bug的大负载如何定义，也就是我之前提到的那个“负载特征”，原文这么说的：“we (manually) figure out which aspect of the workload size can affect the execution time of the loop source (e.g., should we increase the number of mappers or should we increase the size of a file)”。不过他这里是已经知道bug点在哪里，因此只需要通过循环结构对负载特征进行推测即可（可以用符号执行之类的方法）。但是我依然觉得，“负载特征”对于复现bug是目前我认为最关键的点（就是该把具体什么东西调大，什么东西不用管）。

# **调研工作** #
我认为复现时比较难的几个问题：

有些性能bug中，用户给了testcase、环境等，按照步骤做成功率比较高。但是有的性能bug用户只给了bug的“矛盾点”，但没有给测试样例（触发矛盾的负载、命令等），需要自己构造。或者给的不全，只说在xxx比较多的时候/在内存比较紧缺的时候...这中比较宽泛，也需要研究人员自己构造。自己构造的最大问题就是对软件机制不熟悉，对配置的工作场景不熟悉，构造出来的测试很可能只是没有“构造对”，而不是没出现应有的bug。

另一个问题就是non-determistic的问题。往往是因为资源竞争导致的bug会有这类问题。复现需要特殊的timing。解决timing问题似乎有很多相关的工作在做。之前读过的一篇yutingting组解决进程间bug复现的文章就解决了这个问题。

最后还有一小部分是用户自己完全对问题的原因没有感觉，没尝试过自己debug，因此只能全部罗列自己的环境是什么、输入是什么、负载是什么、问题是什么，这样的问题也是很难复现，因为完全模拟用户的全部环境是很困难的。