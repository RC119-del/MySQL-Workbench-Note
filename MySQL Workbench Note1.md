# MySQL Workbench笔记1

# 语法

### 一些基本概念：

- row(行)
- column(列)
- primary key(主键)：唯一地表示每一行数据，可以是多个列组合
- foreign key(外键)：对应于其他或自身表格的primary key

### 数据库的创建和删除：

```sql
-- 创建数据库，名为"name_of_database"
CREATE DATABASE `name_of_database`;
-- 通常用反引号包含名称，避免和关键字冲突
-- 关键字大写和小写没有区别，但是一般用大写

-- 展示所有数据库的名称
SHOW DATABASES;

-- 删除名为"name_of_database"的数据库
DROP DATABASE `name_of_database`;
```

### 数据类型：

- INT：整数
- DECIMAL(m, n)：有小数点的数，一共m位数，n位在小数点后
- VARCHAR(n)：字串，长度为n
- BLOB：(Binary Large Object)图片、影片、档案
- DATE：“YYYY-MM-DD”日期
- TIMESTAMP：“YYYY-MM-DD HH:MM:SS”时间

### 表格操作：

```sql
-- 选择要使用的数据库（数据库已经创建）
USE `sql_tutorial`;

-- 创建表格，名为"name_of_table"
CREATE TABLE `student`(
		`student_id` INT PRIMARY KEY,
		`name` VARCHAR(20),
		`major` VARCHAR(20)
);
-- 也可以不加PRIMARY KEY，改为：
CREATE TABLE `student`(
		`student_id` INT,
		`name` VARCHAR(20),
		`major` VARCHAR(20),
		PRIMARY KEY(`student_id`)
);
-- 注意不要把圆括号写成花括号，只有最后一个属性后面不加逗号

-- 展示表格结构
DESCRIBE `student`;

-- 增加一列属性：“gpa”（总共3位、小数2位）
ALTER TABLE `student` ADD `gpa` DECIMAL(3,2);

-- 删除一列属性：“gpa”
ALTER TABLE `student` DROP COLUMN `gpa`;

-- 删除表格
DROP TABLE `student`;

```

### 存储数据：

```sql
-- 存入数据，VALUES括号内要按顺序
INSERT INTO `student` VALUES(1,'Alice','English');
-- 字串用单、双引号均可

-- 存入数据，自己决定填入的顺序
INSERT INTO `student`(`name`, `major`, `student_id`) VALUES('Bob', 'Math', 2);
-- 不填的数据为NULL

-- 查询所有列的所有记录，“*”为通配符，可以改为列属性名
SELECT * FROM `student`;

```

### constraints限制：

- NOT NULL：不可为空
- UNIQUE：不可重复
- DEFAULT + 默认值：设置默认值
- AUTO_INCREMENT：自动每次增加1，当手动设置的值大于计数器当前的值，计数器会更新到设置的值+1

```sql
-- 示例：
CREATE TABLE `student`(
		`student_id` INT,
		`name` VARCHAR(20) NOT NULL,
		`major` VARCHAR(20) DEFAULT 'History',
		PRIMARY KEY(`student_id`)
);
```

### 修改、删除数据：

```sql
-- 先临时关闭安全更新模式（当前会话有效）
SET SQL_SAFE_UPDATES = 0;

-- 将major为English或French的全部改为Chinese
UPDATE `student`
SET `major` = 'Chinese'
WHERE `major` = 'English' OR `major` = 'Franch' ;

UPDATE `student`
SET `name` = 'Candy', `major` = 'Physics'
WHERE `student_id` = 1;

-- 删除
DELETE FROM `student`
WHERE `student_id` = 3;

DELETE FROM `student`
WHERE `major` = 'Physics' AND `score` < 60;
-- < > <= >= <>

-- 全部修改、删除，则不写WHERE语句即可

```

### 查询数据：

```sql
-- 查询，SELECT后面的是属性
SELECT `name` FROM `student`;

-- 查询并排序（默认：升序）
SELECT *
FROM `student`
ORDER BY `score`;

-- 查询并排序（升序）
SELECT *
FROM `student`
ORDER BY `score` ASC;

-- 查询并排序（降序）
SELECT *
FROM `student`
ORDER BY `score` DESC;

-- 对于`score`一样的，进行`student_id`排序
SELECT *
FROM `student`
ORDER BY `score`, `student_id`;

-- 只需要前3个结果
SELECT *
FROM `studennt`
-- ORDER BY `score` DESC
LIMIT 3;

-- WHERE限制
SELECT *
FROM `student`
WHERE `major` = 'English';

SELECT *
FROM `student`
WHERE `major` IN('History', 'English', 'Math');
```

多个关键字的顺序：

WHERE > ORDER BY > LIMIT

先选取再排序再限制数量

```sql
-- 将employee的branch_id关联到branch，sup_id关联到自身
-- 将branch的manager_id关联到employee

CREATE TABLE `employee`(
		`emp_id` INT PRIMARY KEY,
		`name` VARCHAR(20),
		`birth_date` DATE,
		`sex` VARCHAR(1),
		`salary` INT,
		`branch_id` INT,
		`sup_id` INT,
);

CREATE TABLE `branch`(
		`branch_id` INT PRIMARY KEY,
		`branch_name` VARCHAR(20),
		`manager_id` INT,
		FOREIGN KEY (`manager_id`) REFERENCES `employee`(`emp_id`) ON DELETE SET NULL
);

ALTER TABLE `employee`
ADD FOREIGN KEY(`branch_id`)
REFERENCES `branch`(`branch_id`)
ON DELETE SET NULL;

ALTER TABLE `employee`
ADD FOREIGN KEY(`sup_id`)
REFERENCES `employee`(`emp_id`)
ON DELETE SET NULL;

-- 创建client表格
CREATE TABLE `client`(
		`client_id` INT PRIMARY KEY,
		`client_name` VARCHAR(20),
		`phone` VARCHAR(20)
);
-- 创建works_with表格
CREATE TABLE `works_with`(
		`emp_id` INT,
		`client_id` INT,
		`total_sales` INT,
		PRIMARY KEY(`emp_id`, `client_id`),
		FOREIGN KEY(`emp_id`) REFERENCES `employee`(`emp_id`) ON DELETE CASCADE,
		FOREIGN KEY(`client_id`) REFERENCES `client`(`client_id`) ON DELETE CASCADE
);

-- 现在employee和branch两个表格，在插入数据时都会因为外键无法找到对应项而报错，
-- 解决方法是先在外键处填入NULL，之后再修改
INSERT INTO `branch` VALUES(1, '研发', NULL);
INSERT INTO `branch` VALUES(2, '行政', NULL);
INSERT INTO `branch` VALUES(3, '资讯', NULL);
INSERT INTO `employee` VALUES(206, '小黄', '1998-10-08', 'F', 50000, 1, NULL);
INSERT INTO `employee` VALUES(206, '小绿', '1985-09-16', 'M', 29000, 2, 206);
INSERT INTO `employee` VALUES(206, '小黑', '2000-12-19', 'M', 35000, 3, 206);
INSERT INTO `employee` VALUES(206, '小白', '1997-01-22', 'F', 39000, 3, 207);
INSERT INTO `employee` VALUES(206, '小兰', '1925-11-10', 'F', 84000, 1, 207);

UPDATE `branch`
SET `manager_id` = 206
WHERE `branch_id` = 1;
-- 207 2
-- 208 3

-- 新增cilent和works_with的数据
```

### 聚合函数：

```sql
-- 获取员工的人数
SELECT COUNT(*) FROM `employee`;

-- 获取某项不为NULL的数量
SELECT COUNT(`sup_id`) FROM `employee`;

-- WHERE限制
SELECT COUNT(*) FROM `employee` WHERE `birth_date` > '1970-01-01' AND `sex` = 'F';

-- 获取平均值
SELECT AVG(`salary`) FROM `employee`;

-- 求和
SELECT SUM(`salary`) FROM `employee`;

-- 获取最大/最小值
SELECT MAX(`salary`) FROM `employee`;
SELECT MIN(`salary`) FROM `employee`;
```

### wildcards通配符：

- %
    
    多个字符
    
- _
    
    一个字符
    

```sql
-- 获取电话号码尾号是123的客户
SELECT *
FROM `client`
WHERE `phone` LIKE '%123';

-- 获取生日在12月的员工
SELECT *
FROM `employee`
WHERE `birth_date` LIKE '_____12%';

```

### union并集：

```sql
SELECT `name`
FROM `employee`
UNION
SELECT `client_name`
FROM `client`
-- UNION...
;
-- 要求合并的属性数目相同且相应属性所属的类型相同

SELECT `emp_id` AS `id`, `name`
FROM `employee`
UNION
SELECT `client_id`, `client_name`
FROM `client`
-- AS后是合并以后的属性名称，默认使用第一次选取的属性名

```

### join连接：

```sql
INSERT INTO `branch` VALUES(4, '摸鱼', NULL);
-- 根据ON后的规则横向连接
SELECT *
FROM `employee`
JOIN `branch`
ON `emp_id` = `manager_id`;

-- 若只需要选取部分属性
SELECT `emp_id`,`name`,`branch_name`
FROM `employee`
JOIN `branch`
ON `emp_id` = `manager_id`;

-- 如果出现不同表格有相同属性名称，用`表格名`.`属性名`
SELECT `employee`.`emp_id`
FROM `employee`
JOIN `branch`
ON `employee`.`emp_id` = `branch`.`manager_id`;

-- 左边表格全部显示，右边没有匹配则显示NULL
SELECT `emp_id`,`name`,`branch_name`
FROM `employee`
LEFT JOIN `branch`
ON `emp_id` = `manager_id`;
-- LEFT改为RIGHT则右边表格全部显示
```

### subquery子查询：

利用第一次查询的结果进行查询

```sql
SELECT `name`
FROM `employee`
WHERE `emp_id` = (
		SELECT `manager_id`
		FROM `branch`
		WHERE `branch_name` = `研发`
);

-- 如果第一次查询有多个结果，把等号改为IN
```

### on delete（设置外键时）：

- ON DELETE SET NULL
    
    删除时，将外键设为NULL
    
- ON DELETE CASCADE
    
    （级联）跟着一起删除一行
    

### 个人总结的一些细节：

- 判断值为NULL时要用IS NULL或IS NOT NULL，用=无效
- 自增值的计数器只会在手动设定值更大的时候进行更新
- DISTINCT去重查询如果涉及多个列属性，只有这几个属性都相同才是重复记录
- OFFSET是跳过最前面的记录数，与LIMIT一起用
- 子查询返回的值有两种情况：
    1. 返回单个值。若为NULL，外层查询时会显示NULL
        
        外层查询往往有两种情况：
        
        1. 用作WHERE的判断
        2. SELECT (<子查询>) AS <别名>
    2. 返回结果集。若为空表，不会自动填充NULL。必须在子查询后面用AS设置别名

# python连接

1. VSCode终端
    
    pip install mysql-connector-python
    
2. import mysql.connector
3. connection = mysqlconnector.connect(host = ‘<位置>’, port = ‘<连接通道>’, user = ‘<使用名称>’, password = ‘<密码>’)
    
    前两个在Workbench进入时可见
    
4. cursor = connection.cursor()
5. cursor.execute(’<指令>’)
6. cursor.close()
7. connection.commit()
8. connection.close()