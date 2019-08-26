# packages详细介绍
&emsp;&emsp;最近在程序开发中接触使用了Oracle，学习到了存储过程以及包的使用，两者都可以将一段sql语句或sql集合经过编译存储在oracle中。以达到简化应用开发人员的工作，减少数据在数据库和应用服务器之间的传输功能。
## 代码详解
```sql
-- 包的创建
create or replace package PKG_NAME is

  -- Author  : HB
  -- Created : 2019/8/26 9:13:14
  -- Purpose : 管理移动端机构/系统参数配置
  
  -- Public type declarations
  type <TypeName> is <Datatype>;
  
  -- Public constant declarations
  <ConstantName> constant <Datatype> := <Value>;

  -- Public variable declarations
  <VariableName> <Datatype>;

  -- Public function and procedure declarations
  function <FunctionName>(<Parameter> <Datatype>) return <Datatype>;

end PKG_NAME;
```