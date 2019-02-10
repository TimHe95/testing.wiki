本周组会前我复现4个mariadb的性能bug，也得到了它们的分布。
本周组会后进度主要针对组会中提出的一个问题展开。

我的工作的目的是验证性能分布可以作为性能测试的test oracle，在本周三组会中，大家对此提出了一个建议：[详见](https://bitbucket.org/bugdiagnoseshuqi/hehaochen-bugreproduce/issues/1/feature-test-oracle)。简单来说就是：想要说明性能bug的分布feature可以作为test oracle（比如‘突变点’这一特征），就必须要说明这种feature只有在发生性能bug时才会出现，而在正常情况下不会出现。我目前只是通过复现bug得到了一些bug的分布feature，还没有得到正常的分布feature。

这周我就在写一个针对mariadb的自动化性能分布测试工具，尝试得到一些正常性能分布的feature。工具是这样设计的：以sysbench工具提供的测试脚本为基础（read_and_write测试、update_index测试、bulk_insert测试等等），工具每次测试改变负载和配置这两类参数，然后得到相应的性能指标（latency per request）。实施时我遇到以下几个问题：

1. mariadb的配置项有数百个，需要人工甄别影响性能的配置，在这些影响性能的配置中，又要甄别哪些是和当前这个测试（如read_and_write测试）有关的。
2. 负载的有很多可变化的地方，有表的大小，read_and_write中read和write的比例、read里不同类型的read所占的比例等等等等。首先要甄别哪些和当前这个测试如read_and_write测试）有关，然后要选择一种抽样方法来给这些（如上述的比例等）负载特征赋值。

我是这么处理的：在上述1&2中，我人工甄别出来的和性能相关且和当前测试（read_and_write测试）相关的配置 + 和当前测试（read_and_write测试）相关的负载 总共有43个，每个有2-6个不同取值。这个数量其实还是精挑细选、刻意删减的结果。即便如此，如果想要得到这43项中，任何两项作为自变量、枚举两项全部取值组合测得的性能分布是绝对不可能的，我目前的做法是：因为43个里面主要是配置项比较多，所以我要对配置项按照功能划分一下子空间：比如buffer类型的几个配置两两要组合并枚举全部两项取值组合测分布，控制并发的几个配置要两两组合并枚举全部两项取值组合测分布。。。不同类型的配置也也会组合起来测，但是大大减少两项取值组合数。抽样用到的工具是贾师兄推荐的pict，的确比较好用，最后生成了6w多个测试样例。每个测试样例长这个样子：

```
#!bash

./mysqld_safe  --innodb-adaptive-hash-index=ON --innodb-buffer-pool-instances=8 --innodb-buffer-pool-size=4000M ......省略若干配置...... --innodb-encrypt-log=OFF --innodb-encrypt-tables=OFF --innodb-file-per-table=ON --innodb-fill-factor=10 --innodb-log-file-size=200M

sysbench oltp_write_only.lua  --mysql-socket=/tmp/mysql.sock --mysql-user=root --table-size=1000000 --tables=2 --mysql-storage-engine=innodb ......省略若干负载选项...... --point-selects=5 --simple-ranges=5 -non-index-updates=10 prepare

sysbench run

sysbench cleanup

./mysqladmin shutdown 
```
生成好了测试样例后，但是花了很多时间在调试各种配置bug上，因为有些配置和配置之间、配置和负载之间有很多约束，我已经从官方文档中知道了并且避免违反了一些，可是还有一些是文档里没说的，一旦违反，会发生各种奇怪的问题。不过最后还是写了一个初版的工具，可以跑起来了。下周跑一跑看看得到的分布如何，以及检验一下我在上面描述的抽样方法如何。[代码(sample.py)及抽样结果(4_4.txt)](https://bitbucket.org/bugdiagnoseshuqi/hehaochen-bugreproduce/src/master/auto-test/)。