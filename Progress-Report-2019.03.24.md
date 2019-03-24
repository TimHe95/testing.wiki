# 1.阅读论文

## Redundant Loads: A Software Inefﬁciency Indicator  
* **会议：ICSE 2019**  
* **作者**：威廉玛丽的[刘旭组](http://www.cs.wm.edu/~xl10/) 这位老师发的会议主要集中在“计算机体系结构/并行与分布计算/存储系统”领域的A会里面  

### Motivation  
软件性能问题很严重，为了解决性能问题，编译器优化可以帮助开发者找到一些低效代码，但只能局限于静态分析出的低效代码；profile方法可以找到耗时最久的代码但无法判别其是“fruitful”（我感觉这个词比lushan的“consume”要好）还是“waste”；Whole-program fine-grained monitoring的方法可以解决上述两种方法解决不了的问题。然而当前Whole-program ﬁne-grained monitoring的研究工作只能解决下面这几种问题：  
* symbolic equivalence  
* dead memory stores  
* operations writing same values to target registers or memory locations


## View-Centric Performance Optimization for Database-Backed Web Applications  
* **会议：ICSE 2019**  
* **作者**：Shan Lu组  

