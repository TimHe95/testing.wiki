1. 和徐师兄一起总结了关于配置相关的性能bug的definition（ppt definition页）、classification of symptom（ppt classification页）

2. 对目前mysql、httpd、tomcat、mariadb中我找到的配置相关的性能bug，按照这个分类进行归类。

3. 这周找完了mariadb中所有的可能存在的（另外几个软件之前已经找完）配置相关的性能bug（本周新加10个），下面看mongodb的。 找的方法：先用关键词搜索法“performance，slow，slowdown，take long，ages，latency”找已经被开发者Fix的性能bug，然后再从上述结果里埃个人工分析是否和配置相关。

4. 根据上周会议讨论结果，重复检查文件系统中，performance patch所对应的性能问题是否有可能被配置项触发。方法是直接使用google搜索搜索patch标题，就可以找到patch对应的所有commit信息，包括代码、commit message等。结论：由于performance patch总数近2000个，我就随机选了100个来看，以我目前的文件系统知识，感觉没有可以通过配置项改变触发的。