---
title: note3-MySQL基本_新
created: 2026-12-14 15:31:38
---

## 最基础
实操题，最精简了  
包含基础建删库，建改删表  

### 数据库基本语句
**展示所有数据库：**`SHOW DATABASES;`  
注意带有**s**  

**极简建库：**`CREATE DATABASE test;`  

**基础建库：**  
``` sql
CREATE DATABASE test
DEFAULT CHARACTER SET utf8mb4
COLLATE utf8mb4_general_ci;
```

**删除数据库：**`DROP DATABASE test2;`  
注意：删除数据库用**DROP**,更多删除见数据删除  

>随着UTF-8编码的普及，即使只写极简建库语句也是基础建库的效果，允许忽略

### 基础表语句
展示所有表：`SHOW TABLES;`注意带有**s**  

**基础建表**：(考点)  
示例建表：  
``` sql
CREATE TABLE stu1(
stu_id VARCHAR(4) PRIMARY KEY,
stu_name VARCHAR(10) NOT NULL
);
```
也就是：  
``` sql
CREATE TABLE 表名(
字段A 数据类型(长度限制) 主键声明,
字段B 数据类型(长度限制) 不许为空
);
```
>不是最简形式，比如说主键与非空并不是必须的，但是为了记忆，故作此形式  

**改表：**(考点)   
- 新增字段
    ``` sql
    ALTER TABLE 表名
    新增 COLUMN 字段名 数据类型(长度限制) AFTER 位于哪一个字段后;
    ```
    例如：  
    ``` sql
    ALTER TABLE stu1
    ADD COLUMN stu_gender CHAR(1) AFTER stu_name;
    ```      
    
- 删除字段  
    ``` sql
    ALTER TABLE 表名
    删除 COLUMN 字段名;
    ```
    例如：  
    ``` sql
    ALTER TABLE stu1
    DROP COLUMN stu_gender;
    ```     

>拓展：可使用`RENAME A TO B`更改字段名称  
>新建字段需指出位于何处以及类型，而删除字段无需完全指出，切勿直接套用  

**删除表**：`DROP TABLE stu1;`  

### 插入数据
格式：  
``` sql
INSERT INTO 要插入数据表
VALUES('字段A数据','字段B数据'),
('字段A数据','字段B数据');
```
例如：  
``` sql
INSERT INTO stu1
VALUES('P03','zhaolui'),
('P04','liuqi');
```
多个数据使用,号分隔，切记数据与对应字段需要一一对应  
一个字段如临时没有数据，可以插入`NULL`表示空数据  
字符类型的字段例如`CHAR``VARCHAR`可使用`' '`代替空值，其余的字符类型需使用`NULL`表示空值  

### 基础改数据
可能涉及一些查询语句的用法，可以参考后面的笔记，现在先简要列出部分：  
`UPDATE`改表关键字  
`SET`设置字段内容  
`WHERE`筛选  

**改指定字段的所有数据：**  
``` sql
UPDATE student5
SET scholarship = 500
```
执行语句后，表student5中的各个对象的字段scholarship的值都会变成500  
注意：`UPDATE`后直接接表名，无需再接`TABLE`  
注意：执行该语句则表中的**所有对象的该字段的数据**都会被**更改**，一般用于重置操作  

**改指定对象的指定字段：**  
``` sql
UPDATE student5
SET scholarship = 500
WHERE student_id = 'S016'
```
执行语句后，表中只有符合条件student_id的字段为`S016`的，该对象的scholarship字段才会被修改成为500  