本周人工识别了LevelDB和RocksDB的195+27（数字怎么来的见下表）个bug。

| DB | 配置项个数 | issue个数(closed issue) | 用slow等关键词搜索后(closed issue) | 人工检查所有case后(perf-related)+(conf&perf-related) |
| ------ | ------ | ------ | ------ | ------ |
| [google/levelDB](https://github.com/google/leveldb) | [13](https://github.com/google/leveldb/blob/master/util/options.cc) | [376](https://github.com/google/leveldb/issues) | 27 | 8+**1** |
| [facebook/RocksDB](https://github.com/facebook/rocksdb) | [105](https://github.com/facebook/rocksdb/blob/master/examples/rocksdb_option_file_example.ini) | [1384](https://github.com/facebook/rocksdb/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aclosed) | [195](https://github.com/facebook/rocksdb/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aclosed+performance+OR+slow) | 13+**4** |

issue少的原因： 
* 用户遇到不懂的问题也会在上面问  
* 很多issue是用户觉得是性能问题，其实只是他们配置的不好导致的  

KeyValue型数据库中，我另外还找到了Apache Ignite这个软件，它的issue比较多。