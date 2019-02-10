1.阅读B会SOCC’14论文PerfScope: Practical Online Server Performance Bug Inference in Production Cloud Computing Infrastructures。这篇论文诊断Hadoop, HDFS, Casandra, Tomcat, Apache, Lighttpd, MySQL这几款软件的性能bug。他们分析了228个bug，“因为时间原因”只复现了其中12个。他们通过分析228个发现性能bug多是由于系统资源导致的，程序和系统沟通的渠道就是系统调用。因此他们通过软件运行过程中的系统调用序列（包括顺序、频率）进行分析，发现可能影响性能的系统调用模式，异常的系统调用模式会被映射到函数，于是就知道了哪些函数可能导致了性能问题，帮助开发者诊断。文章主打不需要插桩、不需要软件源码（如果只监测系统调用和函数就不需要这两样东西），但同时工具所能给出的结果也是较为粗粒度的。
这篇文章没有考虑配置，这一点他自己也明确说了。我就在看这篇文章提到的bug以及继续之前看这些软件其他的性能bug特征。我觉得最后可能是要落到配置上，因为相关的工作是比较少的。
2.调试log补全工具。。。
@shanshanL