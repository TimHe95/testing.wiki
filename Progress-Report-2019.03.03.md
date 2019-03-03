1. 看MongoDB bug约25个。
2. 总结root cause，见下表：  
![Root cause](https://s3-ap-northeast-1.amazonaws.com/haochenhe-public/rootcause.png)  
上表总结的root cause只是我自己目前总结的version1，还有待开会讨论。
3. 修改ppt，其中包括对之前总结的分类进行了一点调整，周一会邮件发出来
4. 开始找PostgreSQL bug，（同时也是下周工作）该软件的bug与文件系统bug类似，都是通过mailing list报的，支持关键词搜索，但是缺少标签（是否是bug，是否被修复，严重等级...）  
5. 之前说的要看Apache Ignite（k-v型数据库）的bug，但我初步调研了一下发现这个软件多是在分布式环境下使用的，报的和性能有关的bug也多是分布式相关，因此这个软件放下。