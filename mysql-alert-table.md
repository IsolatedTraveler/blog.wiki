# 更改表结构
```sql
/** 查询表结构基础数据
  * TABLE_SCHEMA     表的拥有者
  * TABLE_TYPE       表的类型
  * ENGINE           表的引擎方式
  */
SELECT * from `information_schema`.tables As t;
// 生成表结构更改语句
SELECT GROUP_CONCAT(CONCAT( 'ALTER TABLE ' ,TABLE_NAME ,' ENGINE=InnoDB; ') SEPARATOR '' )
    FROM information_schema.TABLES AS t
    WHERE TABLE_SCHEMA = 'qdm210374289_db' AND TABLE_TYPE = 'BASE TABLE' AND ENGINE <> 'InnoDB';
// 复制生成的语句执行
```