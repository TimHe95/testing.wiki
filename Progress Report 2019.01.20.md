# 一、周三开会前： #
## **1.阅读论文 TaxDC: A Taxonomy of Non-Deterministic Concurrency Bugs in Datacenter Distributed Systems** ##

* 会议：ASPLOS 16
* 作者：Shan Lu 组
* **DC bugs**: distributed concurrency bugs(分布式系统中的concurrency bugs)

本文调研的软件是MapReduce、Yarn、HBase、Cassandra、ZooKeeper等分布式软件。bug的来源是CBS database（选取这个库的理由是JIRA上有3w多issue，DC bug又不容易用关键词搜全，所以从JIRA上找太多了。CBS是一个前人筛出来的库，每个bug都有如‘concurrency’的标签）的**104个DC bugs**。这些bug作者都进行了开源，公布了他们整理后的bug，命名为TaxDC，每个bug都有详细的描述和分类等。作者希望这个可以作为后人相关研究的一个benchmark。

作者从如**何触发DC bug**（timing上的要求、是否发生crash...）、**DC bug会造成哪些影响**（silent or explicit？...）、**DC bug是如何修复的**三个角度对这104个bug展开调研。并根据这些调研的finding，得到一些lesson，启发后人相关工作的着力点。调研的时间：**multi-people-year effort**。

**一、触发**  

作者把触发DC bug所需要的条件分成三方面：timing的条件、是否要出现faults,timeout等现象、若出现出现几次。文章里有很详细的分类数据，我这里列出一些我认为比较有意义的结论：  

* Many DC bugs need complex input preconditions, such as faults (63%), multiple protocols(运行在分布式软件中的分布式协议) (80%), and background protocols (81%).然而现在已有的DC bug的检测、诊断工具没有考虑软件需要出现faults等情况。作者的调研启发后续研究工作要更多关注这些触发DCbug的条件。  

* The timing conditions of most DC bugs only involve one to three messages, nodes, and protocols (>90%).这意味着触发DCbug不需要很大的集群，这使得对DCbug的检测、诊断不需要在大集群上进行。  

**二、影响**  

* 最早可观测的范围：47%的DCbug会最早在单个节点上可以被检测出来, 53%的DCbug最初不会在单个节点上有什么征兆而是随着影响传播，造成了全局性（2个以上节点）影响才会可能被发现，他们在造成全局影响前是无法在本地被检测出来的。  

* 是否有明显的oracle：53%的DCbug有明显的oracle（如memory exceptions），47%的DCbug没有很好的oracle（如one node hang等）

> 这里和性能问题遇到的challenge是一样的，都是缺少oracle。正如文中这句话所说：  

*“Conversations with the authors suggest(指本文作者和其他论文作者的对话) that their target systems do not deploy detailed speciﬁcations(和test oracle是一个意思), and thus some bugs are left uncaught.** Deploying generic “textbook” speciﬁcations** (e.g., “only one leader exists”) **does not help as they could lead to false positives** (e.g., ZooKeeper allows two leaders at a single point in time).”*  

> 这句话是说对于分布式系统中的concurrency bug，无法找到一个规范、通用、适用于绝大多数DCbug的test oracle。就像它举的例子：“only one leader exists”在ZooKeeper里是正常现象，但是在其他分布式软件中可能就代表了发生了问题。因此开发者们还是更愿意优先去修复那些有明显orcale的DCbug。

**三、修复**

* A small number of ﬁx strategies have ﬁxed most DC bugs. 主要的发现就是修复这些DCbug都不需要引入新的代码逻辑，大多数是复用已有函数、禁用某个功能等等

> 我试着去看了一下原始的bug report，感觉理解难度上比webserver要难得多，感觉必须要熟练使用过这些软件才能知道这些用户和开发者在说什么。这也难怪他们看这100来个bug需要花一年时间。

## **2.看了10个左右apache（httpd、tomcat）的性能bug** ##

# 二、周三开会后： #

## **1.阅读文章 A Study of Linux File System Evolution** 我看这篇文章的目的主要是学习文件系统中的性能问题是什么样子 ##

* 会议：FAST'13(best paper)
* 作者：Shan Lu 组

### (1)Methodology ###

对于Linux File System来说，我们能拿到的演化历史就是演化过程中的patch、开发者与用户的讨论（bugzilla、LKML）。

作者通过演化历史中文件系统的patch来分析文件系统的evolution。之所以通过patch，是因为其他演化数据来源：Linux Bugzilla和mailing lists(LKML) are not as well organized as final patches, and may only contain a subset or superset of final changes merged in kernel. 我也去看了linux bugzilla和LKML，我发现linux bugzilla的特点是**数量少**--很多人可能有问题不会到bugzilla上报；LKML的特点是**完全无标记**--如果不人工看，无法知道某个讨论是否和文件系统相关、和性能相关、是否是bug、是否被修复等等。

选取哪些文件系统？条件1:Open-source local file systems 条件2:include diverse reliability features,data structures, performance optimizations, advanced features

因此，作者选择分析Ext3, Ext4, XFS, Btrfs, ReiserFS, JFS这6个文件系统的总共5079个patch（from Linux 2.6.0(Dec ’2003) to 2.6.39 (May ’2011)）。这些是真正被加入到内核源码的patch，来源与linux内核的changelog。这5079个patch也是完全无标记的，但作者们通过人工分析，为这5079个patch进行了详细的标注（如是否和性能相关等）并公布。

> **一开始和徐师兄讨论之后我是准备去看xfs,Btrfs,Ext2,ext3,Ext4,minixfs,F2fs,FUSE这几个文件系统的bug，但我发现这篇文章已经总结了很好的数据集，所以我觉得可以用他们的数据集。**

## (2)和文件系统性能有关的Findings ##

1. nearly50%的patch都是“maintenance patch”（代码重构等），文章中剩下的所有finding都是针对剩下的50%非“maintenance patch”的。 nearly40%左右的的patch是修复bug的。 **8%的patch是提升性能的**。 7%的patch是增加软件可靠性的。

2. 8%的和性能有关的patch的分类：  
![屏幕快照 2019-01-19 下午9.41.16.png](https://bitbucket.org/repo/4pabrKk/images/180622264-%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-01-19%20%E4%B8%8B%E5%8D%889.41.16.png)  
数量分布：*sync*, *access*, and *sched* each account for a quarter of the total;

## (3)关于40%的和文件系统有关的功能性bug ##

1. 作者对这些bug进行了详细的调研，包括bug的root cause、consequences(corruption, crash, error, deadlock, hang, leak, wrong)、哪个文件系统的哪个模块的“bug数➗代码行数”更多（意味着更容易出现bug）、root cause和consequences的关联等。

> **Mai提到这篇文章中“note that the ‘performance patches’ are separated from the "bug patches”。我也注意到这一点，也就是说performance improvements在这篇文章的作者看来并非bug，而是开发者做的一些性能优化。那么这里就有一个问题，开发者是如何意识到某段代码可以被优化的呢？我看了其中的一些patch，1.非常难懂、2.并没有找到证据可以证明：是用户发现了文件系统的slowdown才使得开发者进行修复。这样一来就有了一个问题：尽管这篇文章有比较好的带各种标签的patch，但如果要想得知软件打补丁前性能问题的及其相关的配置、workload是非常难的。如果我们不用这篇文章的数据集，那么就需要去看maillist。看maillist主要面对的困难是：无标签，需要人工筛选哪些和性能有关，哪些是被开发者确认的，哪些和配置有关、和什么配置有关。**

## **2.阅读论文 Automatic Detection of Performance Deviations in the Load Testing of Large Scale Systems** ##

* 会议：ICSE’2013
* 作者：Haroon Malik, Hadi Hemmati, Ahmed E. Hassan（这组人后续也有同类文章，不过所发会议就比较普通了）
* 文章中的术语：“performance counters”的含义：
![屏幕快照 2019-01-20 下午7.10.08.png](https://bitbucket.org/repo/4pabrKk/images/2688699830-%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-01-20%20%E4%B8%8B%E5%8D%887.10.08.png)

### (1)Problem statement ###

Load testing is one of the means for evaluating the performance of Large Scale Systems (LSS). At the end of a load test, performance analysts must analyze thousands of performance counters from hundreds of machines under test.（Load test中，开发者需要分析大量的performance counters（上图中只有18个，实际可能有200个），不现实） 因此，作者希望减少开发者需要分析的性能数据的量。但同时不能漏掉性能问题。

### 方法（和我相似之处）： ###

![屏幕快照 2019-01-20 下午7.26.51.png](https://bitbucket.org/repo/4pabrKk/images/1949968367-%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-01-20%20%E4%B8%8B%E5%8D%887.26.51.png)

首先，需要开展‘baseline test’。就是用软件的某个固定负载持续跑软件（文中实验用的软件没公开），得到200多个performance counter在每分钟的值。作者默认，这个baseline test是没有bug的。跑出来的结果就是完美版本。

然后随着软件开发，更新到了某个版本需要进行一波load test时，用最新版的软件，用和baseline test同样的方法得到200多个performance counter在每分钟的值。

然后用机器学习等方法进行差异比对，筛掉那些在‘完美版本’与在现在版本中取值没什么变化的performance counter。最后留下有信息量的performance counter（作者的实验中最后只留下了18个）。作者认为这18个performance counter所记录的软件每分钟的各种性能指标是可以较方便的被开发者分析的。

performance counter从200个捡到18后，只会漏掉5%左右的性能问题（性能问题是作者人工注入的）。

> 后来我仔细想了一下，发现并不是和我的文章很相同。首先作者没有在测试中考虑负载、配置变化，其次，它的目标只是减少performance counter，并不能告诉大家具体是哪个输入、什么配置会触发性能bug，作者实现的工具的最终结果依然需要较多的人工知识才能到定位出性能问题，而且所研究的问题更加general

## 下周至少看完剩下的三篇文章 ##