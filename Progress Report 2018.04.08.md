# 一、精读Paper
## 1.Understanding and Detecting Real-World Performance Bugs
**PLDI 12**

作者调研109个性能bug(5个软件的)，总结了一些对后人检测、避免、修复性能bug工作的insight，自己也提了一种方法并实现。其中有两个insight我认为比较convinced。

发现之一：有2/3的bug是由于开发者对workload的估计不准确或者对他编写的代码所调用的其他函数的misunderstanding导致的。例如：火狐浏览器在每次进行http请求的时候都会进行垃圾收集操作，以前请求没那么多的时候没有性能问题，但后来用户多了，请求多了，垃圾收集严重影响性能。这就是写这个httprequest函数的人没有对可能的workload进行估计导致的。如果写垃圾收集函数的人注释道“频繁收集可能会影响性能”，那么些httprequest的人也会类似的注释，顶层的架构师也会意识到这一点，这样一来就可以方便进行调整。
> **想法**
有没有可能做一个编码辅助工具，当开发者在写一个函数时，预测这个函数在什么情况下会有性能问题。比如说，一个函数里面的操作是“建立数据库连接-取数据-关闭连接”，那么可与预测这个函数在被反复调用时可能会有性能问题(比如在for中出现时)。再比如，一个递归函数，开发者能否对工作负载进行简单的预测，当负载满足什么条件时可能for会变得低效(就像分析排序算法在什么条件下达到最坏复杂度一样)。有了这些预测，那么其他开发者再用这些函数时就会小心，避免出现底层这些函数提到的可能导致低效的情况出现，比如怎加一个if判断workload如果会导致低效，则换种处理手段。再比如避免在for中使用某个函数。问题是如何对一个函数进行预测？我认为可以总结pattern如：带有数据库链接操作的函数不应出现在for中等等。这样的好处第一是可以在最开始时防止一些性能bug，而且实验比较好做，只需要看一下预测出来的东西是不是和bug匹配即可。

> 这个想法是我看完调研的结果发现的，然后作者果然也在后面写了，有人做过类似的工作：Performance assertion checking. SOSP’93和Asserting performance expectations. Supercomputing’02.但是应该没有做到上面提到的想法，也就是在注释中加入对负载的预测，不过这是12年的文章，虽然LuShan没在这个点上延伸，但可能别人做了，有待考证。



发现之二：作者在本文提到的以及加上我看的论文总结出的关于性能测试的challenge
1. 很多性能bug缺少test oracle，即下表中"最不显著"的一类

| | 最不显著  | 一般显著  | 显著  |
|:--:|:---------:|:---------:|:---------:|
|**描述**| 任何输入都是同样的速度，难以检测(比如在启动时的性能bug) | 通过输入的对比才能发现的性能问题 | 系统明显变慢，存在不可忍受的延时 |
|**如何发现**| 软件间对比才能发现 | 软件内部不同输入对比能发现 | 不需对比即可发现 |


2. 输入/负载难以构造，绝大部分的性能bug都需要一个很特定的条件或者是large-scale的输入才会出现
3. 功能测试一般只执行一遍程序，而要想测出性能bug，必须要测好几遍

> **想法**
对于挑战1，结局方法已经在表中第二行，作者也在16年一篇性能故障诊断的文章中用到了。
对于挑战2，做诊断不需要考虑，因为用户会提供负载和输入。但是做测试如何构造。我想了有两个出路：第一，将测试锁定在回归测试，假定patch前版本无性能问题，patch后版本有性能问题，那么回归测试只需要测patch所改变的一点点程序语义即可，当然，这也可能是困难的，因为一个某一段代码可能被很多地方使用，还会有很多东西要测，还会遇到难以构造输入的问题。第二，针对配置，在Early Detection of Conﬁguration Errors to Reduce Failure Damage（OSDI'16）文章中，作者发现，配置变量一般都不会传播到程序很深的地方，也就是说受到配置影响的程序代码不会太多，也就是说我只需要测到配置影响的部分代码。这样在构造输入的时候，可能就可以缩减输入空间，更容易测到和配置有关系的性能问题。再更进一步，可以针对配置进行回归测试，当一个配置项被加入到软件中时，对它是否影响性能进行测试。

作者自己提的检测性能bug的方法：对这109个bug代码段进行规则学习，类似于api序列学习，总结出低效的代码段。然后把从a软件学的规则用的a_v2里，也用到b软件里，都可以挖掘到同类型的'潜在的'bug。但是，这种简单的序列挖掘只适用于50/109个bug，剩下59个都没有很好的pattern


## 2.Understanding and Auto-Adjusting Performance-Related Conﬁgurations
**ASPLOS'18**
原文中有这样一段话：“Modern software systems are equipped with hundreds to thousands of conﬁguration options allowing customization to different workloads and hardware platforms.”也就是，作者认为workload不同导致了性能差异，一定是配置本身设置的问题。我觉得和yutingting那篇不一定矛盾，因为软件不同，yutingting调研的是Apache, MySQL and Firefox，LuShan是Cassendra，HBase，Hadoop，Mapreduce，在这篇文章中，合法的性能配置占比是一半：”almost half of PerfConf patches ﬁx performance problems caused by improper default settings。”所以说yutingting那个百分之九十多也不能完全说明问题。

# 二、组会后一点想法

本周组会的时候我又想了一个问题，关于代码自动生成，不知道有没有工作是去调研到底哪些代码值得复用，哪些又是可以软件间复用、哪些又是可以软件内复用。我之前提的那个任务分解问题，我觉得在实际中肯定会遇到几遍是步骤分的很明确、注释也很好，但是实际上代码没有复用的价值，比如说redis里面有这样一段：
```c++
/* This function handles 'background' operations we are required to do
 * incrementally in Redis databases, such as active key expiring, resizing,
 * rehashing. */
void databasesCron(void) {
    /* Expire keys by random sampling. Not required for slaves
     * as master will synthesize DELs for us. */
    if (server.active_expire_enabled && server.masterhost == NULL) {
        activeExpireCycle(ACTIVE_EXPIRE_CYCLE_SLOW);
    } else if (server.masterhost != NULL) {
        expireSlaveKeys();
    }

    /* Defrag keys gradually. */
    if (server.active_defrag_enabled)
        activeDefragCycle();

    /* Perform hash tables rehashing if needed, but only if there are no
     * other processes saving the DB on disk. Otherwise rehashing is bad
     * as will cause a lot of copy-on-write of memory pages. */
    if (server.rdb_child_pid == -1 && server.aof_child_pid == -1) {
        /* We use global counters so if we stop the computation at a given
         * DB we'll be able to start from the successive in the next
         * cron loop iteration. */
        static unsigned int resize_db = 0;
        static unsigned int rehash_db = 0;
        int dbs_per_call = CRON_DBS_PER_CALL;
        int j;

        /* Don't test more DBs than we have. */
        if (dbs_per_call > server.dbnum) dbs_per_call = server.dbnum;

        /* Resize */
        for (j = 0; j < dbs_per_call; j++) {
            tryResizeHashTables(resize_db % server.dbnum);
            resize_db++;
        }

        /* Rehash */
        if (server.activerehashing) {
            for (j = 0; j < dbs_per_call; j++) {
                int work_done = incrementallyRehash(rehash_db);
                if (work_done) {
                    /* If the function did some work, stop here, we'll do
                     * more at the next cron loop. */
                    break;
                } else {
                    /* If this db didn't need rehash, we'll try the next one. */
                    rehash_db++;
                    rehash_db %= server.dbnum;
                }
            }
        }
    }
}
```
这段代码是redis服务器端每隔固定时间，会自动执行一次。每个子功能都和redis数据库有关，但是学习这样的代码段可能只能是开发redis其他模块有用，甚至也没有用，如果简单地拿来学习是不行的。我认为对这样的代码的调研很有必要(如果没人做的话)。因为我之前看了不少ACL的做这个文章很多都在玩花，没有从软件工程角度来看待代码生成这件事，比如之前我看过的生成游戏牌的代码的文章，就只能用于生成本软件，而且主要是机器学习方法上的创新，不知道近年软工的会怎么样。

# 三、bug复现
上周复现的mysqlbug还是没成功，是按操作来的。目前有几个bug（Apache bug 54852；Apache bug 46749；Apache bug 42829；MySQL bug 72703；MySQL bug 77094；MySql-44723）都是合法的配置导致的性能问题，Firefox bug 415489是和LuShan在ASPLOS18那篇里一样是因为多配置项的值不协调导致的性能问题。我给yutingting的一作发了邮件表示想知道他们调研的bug的ID，结果没有理我...下一步我先自己理解一下上述这几个bug，找到能暴露问题的测试方法，调研归纳一个问题：配置是如何影响程序进而导致性能问题的。

# 四、log补全
辅助池师兄手工进行log补全工作，以完善实验。