从postgresql导入cockroachdb的表结构修改：<br>
（1） 去掉继承将原来INHERITS (ir_actions)  表继承语句去掉，修改所有继承此表的表结构。<br>
（2）cockroachdb 中 index 是关键字（ 表ir_model_fields）使用“引号”引起来。<br>
（3）cockroachdb中没有date_part函数，使用extract替换。<br>
（4）cockroachdb btree不支持使用表达式，要去掉。<br>
（5）需要去掉外键否则数据无法导入，由于postgresql是先导数据后创建主键外键索引，而cockroachdb中需要先创建主键，再导数据。<br> 
（6）去掉COMMENT ON语句。<br>
 (7) cockroachdb 不支持create RULE