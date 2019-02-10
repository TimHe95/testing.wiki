1、  测试了mariadb在达到资源极限时的性能图像（耗时久，系统经常崩，需要不断完善自动测试工具）：

[图1](http://www.screencast.com/t/A1zJCRccsQf)，[图2](http://www.screencast.com/t/EZ77J1UpwTJQ)，[图3](http://www.screencast.com/t/t8nKkzlZJ) 不同图的区别是x轴不同。每个图的不同小图的区别是其他配置项的取值不同。

最大的特征是达到资源极限时，相同的负载运行时间可能相差很多大（如图中所见的波动性很大）
第二个特征是系统swapd进程频繁工作（内存不够，频繁使用swap分区）  


2、 将[自动测试工具、bug分类工具](https://github.com/TimHe95/PerfDetector)加好注释重构代码，以后备用。关于这部分工作，虽说‘根基不稳’，不过目前来看也是有意义的。它可以用来证明我找到的pattern是在正常的情况下极少出现的。  

3、 给bug study的表增加信息，正在给以前看的bug增加，同时看了10个mariadb的新bug。（下周开始就全部投入到此部分工作），目前结果还不完善