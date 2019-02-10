# **一、精读paper** #
## **Automated Localization for Unreproducible Builds** ##
**ICSE'18  He Jiang 江贺**
**研究背景**：首先，reproducible Builds是指：同一份源码，build出来的binary应该是完全相同的（每个bit都相同）。但是实际中，可能有各种各样的原因导致两次build有一些细微差异，例如可能用了timestamp等宏，或者build环境的语言等不同，使得binary不同，这就是Unreproducible Builds。近年来reproducible Builds变得越来越火，一个很大的诱因：2015年出现的XcodeGhost病毒。该病毒通过非官方下载的Xcode传播，能够在开发过程中通过CoreService库文件进行感染，使编译出的App被注入第三方的代码，向指定网站上传用户数据。如果软件能够做到reproducible Build，那么就可以通过简单校验让用户来判断他的软件有没有被植入恶意代码。另一方面次要原因，reproducible Build使得binary的一致性有了保证，对一些特定的bug诊断有帮助。

所以本文主要是研究，当出现Unreproducible Builds的情况时，究竟是源码中哪个文件(makefile、cpp、h、inc...)导致的。

**历史地位**：当前，如果出现了Unreproducible Builds，开发人员只能人工诊断问题，没有自动化方法。有前人提出过reproducible Build的重要性和一些挑战和难点，但是没有提出解决方案。一般bug的localization方法不适用于这一类问题。因此作者说，there have not been studies on localizing files that cause unreproducible builds.

**方法**：工具的输入是：两个由同一份源码在不同环境中，由同一版本的统一编译器（这个作者没说，是我的理解）编译出的，具有一些差异的binary；以及在build过程中由make软件产生的build log；以及软件的源码树。输出是：ranklist of culprit files in source files.

流程是：首先根据输入，可以知道两个binary到底是哪里不同（例如文中例子-两个有差异的dietlibc可执行程序），粒度可以到库文件（例如例子中的libcompat.a静态库文件）。然后根据文件名（libcompat.a）**从make的日志中**，可以找到和这个文件（libcompat.a）有关的make命令（如 gcc -o...等）和其他一些make日志中的有关信息。这里找有关命令和信息时用的方法不是简单通过关键词匹配，而是用TF-IDF，这样可以减少一些无关的结果。有了这些信息，用文本相似度比对方法，找到产生这些信息的相关文件，如对应的makefile文件等。这样找到的文件是不够精确的，作者又用了一种过滤机制进行进一步筛选。作者从历史issue中找到了14个宏定义，这些宏在不同环境中是不同的，因此可以认为是导致Unreproducible的原因。然后工具扫描一遍上一步中有这几个宏的文件，提高他们的权重。最后把这些文件以ranklist的方式报给开发者。

**实验**：实验缓解作者展示了调研的结果--导致Unreproducible的原因有哪些。调研了Debian的1716个issue，root cause分为14个类别，但是因为源码缺失等原因，只能复现671个Unreproducible build。这671个落在了4个类里面。精确度方面，工具给出的排名第一的有问题的文件真正被打了patch的比例是47.09%，排名前十是79.28%。此外，作者还验证了，使用两种手段进行定位，比单独使用其中任何一种的效果都要好。

> 文章idea比较新颖，虽然手段比较粗糙，但是属于开创性的工作。虽然本文属于故障定位，和bug复现不太一样，但是我在之前调研的时候都没注意到还有这么一类bug，就感觉自己眼光还是没有放宽，只盯着前几年那些文章。

## **COZ: Finding Code that Counts with Causal Proﬁling** ##
**SOSP'15  Best Paper Award     
Charlie Curtsinger(assistant professor)     Emery D. Berger(Professor)**

**背景**：当前性能诊断一般依赖于profile工具，但是profile工具只能告诉开发者哪个函数用时最长，但不能告知哪个函数最应该被优化（optimization opportunities），也就是导致用时长的原因是什么。因此需要一种工具来做这件事。本文仅关注于并行程序领域中的性能问题，如scheduling dependencies等。

**历史位置**：前人工作主要注重如何使得profile更加轻量级，但是在找optimization opportunities方面却很少。少部分关注并行性能问题的研究所能覆盖的问题类别比本文少，精度比本文低。本文是采用了一种‘虚拟优化’的方式，来模拟程序中一段代码真的被优化了，然后看对性能的提升大不大，从而评估这个‘模拟优化’是不是好的。这种方法比较general，不局限于某个类别的性能问题，而且这种“模拟”的思想与真实情况十分相似，也很新颖。

**方法**： 上面说到，作者是通过“模拟优化”某段代码，然后看“模拟优化”前后软件整体性能提升，来评估这段代码是不是真的值得被优化。首先，如何来模拟优化。想要模拟性能变慢兴许可能通过sleep还可能实现，但是想要模拟性能变快如何做呢？肯定不可能跳过一些代码不执行，也不可能在执行某段代码的时候换高性能硬件，更不可能改算法改逻辑做到真的优化。那么作者就提出了这样一种方法：我是要模拟并行程序的优化，那么一次真正的优化的结果如下图所示（t1、t2表示两个线程，f和g分别表示两个函数，他们轮流多次被两个线程调用），反正我最后要计算出的就是这个effect of actual speedup，那么能否通过一些技巧，也能计算出这个effect of actual speedup。

![11.png](https://bitbucket.org/repo/4pABL9j/images/1353753122-11.png)

是可以的，如下图所示，"模拟优化"直接使得函数f运行所减少的时间是浅蓝色部分，其实这段代码是执行了的，而且真正用的时间没有改变，只不过，在这段时间里，**其他所有的并行线程全部进入等待状态**（即灰色部分），营造出一种浅蓝色的这段代码仿佛没有执行的假象。因为强制引入了等待，所以导致程序执行总时间一定是比“模拟优化”前要长，但是长处来的这段时间减去“等待”所用的时间，就可以得到effect of actual speedup。

![22.png](https://bitbucket.org/repo/4pABL9j/images/2445781195-22.png)

**实现**： 使用这种思想，就可以找到一个并行程序中，哪段代码的修复，会对整体的性能有最大的帮助。在实现上，有两个主要的问题：1，如何选择“模拟修复”哪段代码。2，"模拟优化"的程度是多少，也就是让其他并行线程等待的时间是多少。对于问题一，作者的方法是：当软件中，一个新的线程被建立时，对这个线程里面的语句(line of code)进行抽样，每次实验选择一个样本(一条语句)进行优化。对于问题二，程度的衡量标准是：0%的模拟优化代表其他并行线程完全不等待当前模拟优化的代码，即程序正常执行；100%的模拟优化代表其他并行线程等待当前被优化的代码完全执行完再继续执行。如果给定50%的模拟优化，意思就是让其他线程等待当前被模拟优化的代码行执行一半。但是“一半”如何获得呢？我也不知道当前代码要执行多久。方法就是使用一个叫progress points的东西来记录当前代码执行了大概百分之多少，类似于进度条。(这里我理解的被优化的代码行，应该不是普通的代码行，而是函数一类的，不然没法再细分粒度去搞生么progress point了)

**实验**： 作者找了8个并行软件：blackscholes、dedup、ferret、ﬂuidanimate、streamcluster、swaptions、Memcached、SQLite展开实验。结果是什么样子的？举一个例子：

![33.png](https://bitbucket.org/repo/4pABL9j/images/2146315753-33.png)

上图中，横坐标表示“模拟优化”的程度，纵坐标表示程序总体获得的提速。只要这些点中的一些点在图标的靠上的位置，就说明程序总体性能有优化的潜力，当然，能否达到对应的“模拟优化”的程度还要看具体的代码。总体的结果是，在找optimization opportunities方面，准确度十分高。找到的这些optimization opportunities作者也进行了修复，真正取得了预测的提速。

> 这篇文章中所用的模拟优化的思想是最出彩的点，尽管还有些问题，比如模拟的优化能否真的实现，但实验证明准确率是很高的。这篇文章有很多的技术细节，实现难度也比较高，没个多少年经验估计搞不定..

# **二、性能分布测试** #
测试了mysql（innodb引擎）中性能相关的数值类型的配置（人工判别是否性能相关，还有遗漏的），得到如下分布：
首先是分布特征比较明显的，基本都是比较平滑的变化：

![1.png](https://bitbucket.org/repo/4pABL9j/images/111660633-1.png)

还有一些不论怎么改配置、改依赖的配置、改输入都变化不是很大的：

![2.png](https://bitbucket.org/repo/4pABL9j/images/2325585113-2.png)