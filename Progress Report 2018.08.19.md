已完成（绿色的）下面这些数据库软件的bugreport调研。完成即对公开的issue提交网站中搜索performance、slow关键词所出现的所有结果进行筛选，留下和配置相关的。

![调研_numbers.png](https://bitbucket.org/repo/4pABL9j/images/2442955678-%E8%B0%83%E7%A0%94_numbers.png)

目前数量：

![8_12_key.png](https://bitbucket.org/repo/4pABL9j/images/3400044946-8_12_key.png)

略读文章：（C会）ISPA'16 PerfDoc- Automatic Performance Bug Diagnosis in Production Cloud Computing Infrastructures
这篇文章是挖掘系统调用序列来诊断性能bug，和ICSE12年微软的通过stacktrace诊断性能bug的很像，区别是不需要插桩，因此没有额外负载。但是只挖掘系统调用，发现的bug都是和系统调用有关系的，类似与低效的循环这种bug无法诊断。方法：先让软件正常运行（假设没有bug），然后构建一个系统调用行为模型，构建好后就可以在线诊断了，当运行到一个性能bug处时，工具会报出异常，然后提供诊断信息（可疑调用）。其中只用了SOM一种算法，比较简单。实验也就仅仅是找了9个bug，说可以检测出来，且额外开销很小。

我的工作的定位我我目前的理解就是微信上我发您的两个截图。对性能bug这样分类（第二张截图中右边2x4的表所示）是因为我认为这样分的话，可以把我目前看到的工作所能解决的bug区分开。