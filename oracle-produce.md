# oracle 存储过程快速开发
## 快速定义方法定义方法
在sublime中键入以下快捷代码按tab键快速录入
```
/sqlF
```
## 快速定义参数
pl/sql执行以下查询语句获取定义参数语句
```sql
select 'v_' || name || ' ' || table_name || '.' || name || '%type; --' ||
       comments
  from (select LOWER(a.column_name) name, comments, a.table_name
          from user_tab_columns b, user_col_comments a
         where a.column_name = b.column_name
           and a.table_name = b.table_name
           and a.table_name = upper('table_name') order by column_id)
```
## 快速获取参数值
pl/sql执行以下查询语句获取定义参数语句
```sql
select 'v_' || name || ' :=Json_Str(v_Json_Data,''' || name || '''); --' || comments
       comments
  from (select LOWER(a.column_name) name, comments
          from user_tab_columns b, user_col_comments a
         where a.column_name = b.column_name
           and a.table_name = b.table_name
           and a.table_name = upper('table_name') order by column_id)
```