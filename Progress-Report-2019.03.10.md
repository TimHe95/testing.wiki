1. 看mongodb issue 10个
2. 分类LevelDB、MySQL的配置共420个

下表分类是按照周四开会前的分类进行的，即

![](https://s3-ap-northeast-1.amazonaws.com/haochenhe-public/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2019-03-10+%E4%B8%8B%E5%8D%888.50.31.png)

结果如下表：

|  | 个数 | 
| ------ | ------ |
| C1 | 35 | 
| C2 | 81 | 
| C3 | 91 |
| C0 | 165 |
| 废弃/重复 | 48 |
| **Total** | **420** |



然而 Qin老师在会议上提出，C3和C1的区分不明确，因此我与徐师兄讨论后，制定如下分类：

![](https://s3-ap-northeast-1.amazonaws.com/haochenhe-public/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2019-03-10+%E4%B8%8B%E5%8D%886.34.24.png)

同时，针对Qin老师提出的，“bug pattern中，More-than-expected Loss这一类定义不清晰”。我修改了之前的bug pattern的分类如下（主要是拆分了这一类为几个小类）：

![](https://s3-ap-northeast-1.amazonaws.com/haochenhe-public/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7+2019-03-10+%E4%B8%8B%E5%8D%889.21.32.png)

3. 阅读论文【ISSRE'14】 Reproducibility of environment-dependent software failures: An experience report

这篇文章主要是和我之前做的bug复现有关，是韩雪推荐给我的。关于之前和韩雪的合作，我和他联系了，暂时不合作了，不过联系还保持