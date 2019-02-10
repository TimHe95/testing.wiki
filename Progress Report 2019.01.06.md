1.精读**FAST'16**文章**Slacker: Fast Distribution with Lazy Docker Containers**，同时也学习了一下docker原理层面的知识。

下面可能涉及到的几个名词：

（1）docker的镜像(image) ====类比==== 虚拟机文件(直接拖到虚拟机软件中就可以开启这个虚拟机，不用重装系统)

（2）docker的容器(container) ====类比==== 虚拟机文件打开后运行一段时间后的虚拟机状态（此时对虚拟机拍摄快照就等同于将container导出成docker镜像）

（3）部署镜像(image) ==> 从网上（如docker-hub。mysql、apache等等这些公司自己开发了好了软件的镜像后就会上传到这里）下载镜像(如image_of_mysql) + 从image启动一个container + 运行安装的软件（如mysql）

**这篇文章想要解决的问题**：现在大家都在用docker，主要原因之一就是因为镜像的体积小，部署方便。作者调研了镜像在部署过程中影响部署速度的瓶颈。发现镜像在部署时，76%的时间都花在了把镜像从网上下载到本地上（pull命令），这使得docker的优势大大降低，而且下载下来的镜像中只有6.4%的数据是真正会被读取到的（下载很多不会被用到的数据）。

**这篇文章提出的解决方案**：当部署container到了下载镜像这一步时，不要下载完整的镜像，而是下载让应用开启服务所需的最少的那部分。之后运行起来后，再需要什么数据，再去下载。（“minimize startup latency by lazily fetching container data”）这是如何做到的呢？这里有个问题：机器怎么知道什么东西是一开始部署就必须的什么东西可以以后再下载？我的理解是：一开始整个镜像的matadata都是可见的，那么当发现某个文件不在本地时，就去下载即可。

**作者是如何说明他提出的问题的确存在的**：选了57个docker-hub中最火的镜像（这57个占了dockerhub中所有镜像下载量的84%），研究每个镜像部署过程中，各个阶段所需要的时间。发现下载镜像所用的时间是最久的。然后作者又跑了每个部署好的镜像中的软件，用blktrace工具计算了一下在跑应用的过程中，整个镜像里面有多少数据被读了，有多少读都没读过。发现只有6.4%的数据是被读了的（这里只跑了软件的最简单的workload，所以跑更复杂的workload会不会更多以及会多多少文章没有说）。

文章其他部分主要讲的是技术实现，比如修改docker的哪一步分组件以及linux内核的哪一部分可以实现上述思想

**实验验证部分**：主要验证两方面：1.作者实现的工具可以让pull（下载镜像）、push（提交镜像到云）操作提速：  
![屏幕快照 2019-01-02 下午8.15.06.png](https://bitbucket.org/repo/4pABL9j/images/257927897-%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-01-02%20%E4%B8%8B%E5%8D%888.15.06.png)  
横坐标是每一类的镜像，A代表docker原版本的pull、push、运行程序所需的时间，S代表作者工具优化的docker的时间。可以看出pull、push的时间大大缩短，运行程序的时间有所增加。（这是正常的，因为作者的那种‘lazily fetching container data’思想就是把原本pull需要下载的内容分摊到软件运行的过程中）2.作者的工具不会给镜像中的程序带来很大额外的开销（如用sysbench测试mysql在作者工具优化前和优化后的吞吐量）

> 这篇文章是从软件开发周期的角度来优化docker的性能的，目前好像还没有工作来专门把docker作为一类软件来研究它本身运行时的性能问题。

2.略读**FAST'18**文章**Improving Docker Registry Design based on Production Workload Analysis**

这篇文章的角度和上一篇FAST16的文章很像，都是希望提高docker在container的生存周期中某个环节的效率。上篇文章是通过调研发现pull、push在生存周期中占用了大量时间，然后设计了一种lazy pull的方式降低pull、push操作所引发的网络传输。这篇文章是通过大量用户对docker-hub这样的集中的镜像存储服务中的镜像的pull、push的特点分析，优化docker-hub这样的云端设计，提高用户pull和push的效率。

两篇文章的共同点：都是根据docker container生命周期中最费时间的阶段--pull、push的特点从而对该阶段进行优化。
两篇文章的不同点：本文是优化docker-hub这样的集中镜像存储服务，上一篇是优化用户本地docker的pull、push操作设计。

3.目前还没找到有研究docker container在运行过程中遇到的性能问题的文章。我认为docker的performance bug的特点和一般软件的性能问题有所不同：（1）几乎没有看到像平常软件那样的‘低效循环’、‘开发者犯了一个逻辑错误但导致的是性能问题’等（2）更多的原因如上周周报所述，是由于IO、网络两大资源的与主机不匹配、不协调的问题。问题更加底层。

4.我对docker for windows、docker for mac进行了一些IO方面的性能测试：  
docker for mac：  
![屏幕快照 2019-01-04 上午10.41.31.png](https://bitbucket.org/repo/4pABL9j/images/3445882065-%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202019-01-04%20%E4%B8%8A%E5%8D%8810.41.31.png)

docker for windows：  
![123321.png](https://bitbucket.org/repo/4pABL9j/images/1994417482-123321.png)

分析：从两张图上可以看出，docker中挂载主机上的某个目录后（docker/VOLUME列），在这个目录的文件io比主机上或者虚拟机上要慢很多，也比在docker中不挂载目录（docker/noVOLUME列）要慢很多。这与[官方文档](https://docs.docker.com/storage/storagedriver/overlayfs-driver/#performance-best-practices)中提到的‘performance-best-practices’是相反的，这个问题我已经[报给了开发者](https://github.com/docker/for-mac/issues/3436)，但还没有得到回答。

我之所以要做上面这个测试，是因为我发现在docker的论坛里，很多用户遇到的性能问题都是和‘挂载主机某个目录’有关。但我没找到开发者正面的回答这个问题的原因。