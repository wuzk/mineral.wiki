问题1：

Caused by: org.elasticsearch.search.aggregations.MultiBucketConsumerService$TooManyBucketsException: Trying to create too many buckets. Must be less than or equal to: [10000] but was [10314]. This limit can be set by changing the [search.max_buckets] cluster level setting.



 search.max_buckets 目的是限制大批量聚合操作, 规避性能风险

kibana tools里面执行下面语句

PUT _cluster/settings {   
    "persistent": {     
          "search.max_buckets": 50000   
     } 
}



问题2：

SearchError: Request Timeout after 30000ms

kibana安装位置 /home/elsearch/kibana-7.2.0-linux-x86_64/config/kibana.yml

大概73行取消掉#默认30000（30秒）修改为90秒： elasticsearch.requestTimeout: 90000