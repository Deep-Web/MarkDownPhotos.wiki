在mysql中很多朋友都认为字段为AUTO_INCREMENT类型自增ID值是无法修改，其实这样理解是错误的，下面介绍mysql自增ID的起始值修改与设置方法。
通常的设置自增字段的方法：
创建表格时添加：


复制代码 代码如下:


create table table1(id int auto_increment primary key,...)


创建表格后添加：

复制代码 代码如下:


alter table table1 add id int auto_increment primary key 自增字段，一定要设置为primary key.


许多时候希望table中数据的id不要从1开始，像qq， id从10000开始
代码如下：

复制代码 代码如下:


alter table users AUTO_INCREMENT=10000;
 

而且该语句也适用于修改现有表的id上， 比如大批量删除数据后，想id从654321退回123456开始

复制代码 代码如下:


alter table users AUTO_INCREMENT=123456;
 

但是经过实际测试， 单机的Mysql没有问题， Mysql Cluster下是无效的，可能在主键上的机制，还是有所不同，有时间研究一下

在Rails migration中的写法如下：


复制代码 代码如下:


create_table :articles, :options => 'AUTO_INCREMENT = 1001' do |t|   
# xxx todo      
end



设置自增ID从N开始


复制代码 代码如下:


CREATE TABLE TABLE_1 ( ID INT UNSIGNED NOT NULL PRIMARY KEY AUTO_INCREMENT, // ID列为无符号整型，该列值不可以为空，并不可以重复，而且自增。 NAME VARCHAR(5) NOT NULL ) AUTO_INCREMENT = 100;（ID列从100开始自增）


如果想让自增ID从默认值开始只要

复制代码 代码如下:


TRUNCATE TABLE table1 
 