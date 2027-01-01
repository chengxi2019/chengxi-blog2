---
title: note4-外键约束
created: 2026-12-31 17:13:23
---

## 外键

### 定义
外键的定义：外键是表中的一个或一组字段，它引用另一张表的主键或唯一键，用于在两个表之间建立关联，用于强制保证数据的一致性  

通俗版本：外键就是子表向父表提交的引用清单，上面的数据只有在父表中出现，才能被插入至子表中，以免出现未知的情况  

例如：学生张三（子表）想选书法课，而学校已开设书法课、排球课、绘画课（父表）。  
因书法课存在（父表有对应值），张三选课成功。  
李四想选足球课，但学校未开设（父表无对应值），请求被拒（报 1452 错误）；改选排球课后，因排球课存在，选课成功。  

**使用要求：**  
- 1 父表被引用字段必须是主键(`PRIMARY KEY`)，或者是唯一键(`UNIQUE`)，又或者建立普通索引(`INDEX`)  
- 2 父表被引用字段要求唯一(使用建立索引的方法时可能仍然存在重复)  

其他：一个子表可以有多个外键分别引用不同的表  
父表与子表需要位于同一个实例里(服务器)  
必须先建立父表再建立子表，并在创建子表时建立外键联系  

### 使用外键
**添加外键：**  
方法一：  
``` sql
ALTER TABLE 库名.表名 
ADD CONSTRAINT 外键名
FOREIGN KEY (子表字段) REFERENCES 父表名(父表字段);
```

方法二,在创建子表的同时建立外键约束：  
``` sql
CREATE TABLE 子表
    (子表字段)
    PRIMARY KEY 主键字段，
    CONSTRAINT  外键名(仅名称不是字段，常以fk开头)
    FOREIGN KEY (子表字段)
    REFERENCES  父表名(父表字段)
```

**删除外键:**
``` sql
ALTER TABLE 库名.表名 DROP FOREIGN KEY 外键名;
```
**查看外键:**  
可使用`SHOW INDEX`间接看到外键

**例如:**  
方法一：
``` sql
ALTER TABLE test.student5 
ADD CONSTRAINT fk_student5_major_correct 
FOREIGN KEY (major) REFERENCES correct_major_table(major);
```

方法二:
``` sql
CREATE TABLE student6(
student_id VARCHAR(20) NOT NULL PRIMARY KEY,
student_name CHAR(20) NOT NULL,
major VARCHAR(10) NOT NULL, 
CONSTRAINT fk_student_major_info 
FOREIGN KEY (major)
REFERENCES major_info1(major)
) 
```

删除外键:  
``` sql
ALTER TABLE test.student5 DROP FOREIGN KEY fk_student1_major;
``` 