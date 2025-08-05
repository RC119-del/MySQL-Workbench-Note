# MySQL Workbench笔记2

### IN：

```sql
-- 当只有一个属性需要使用IN时
DELETE FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
    WHERE order_date < '2023-01-01'
);

-- 当多个属性需要使用IN时
SELECT * FROM products
WHERE 
  (category, brand) IN (
    ('electronics', 'A'), 
    ('clothing', 'B')
  );
```

### 子查询：

按照子查询返回的情况，分为：

- 标量子查询
- 行子查询
- 列子查询
- 表子查询

当子查询作为值或条件出现（如在WHERE,SELECT中）不需要别名；

当子查询作为临时表出现（如在FROM,JOIN中）必须有别名

在涉及到子查询的时候，最好都起别名且不重复，避免同一张表内外嵌套时逻辑混乱

```sql
-- 标量子查询

-- 用于WHERE条件
SELECT *
FROM students
WHERE score > (SELECT AVG(score) FROM students);

DELETE FROM students
WHERE score < (SELECT AVG(score) FROM students);

-- 用于SELECT的属性（每一行都会通过子查询获得一个返回值，构成一个列属性）
SELECT
		name,
		(SELECT COUNT(*)
		FROM orders
		WHERE user_id = users.id) AS order_count
FROM users;
```

```sql
-- 行子查询

SELECT *
FROM products p1
WHERE (p1.category_id, p1.price) =
		(SELECT category_id, MAX(price)
		FROM products
		WHERE category_id = 3);
-- 上述例子的p1只是给products起了别名，完全等价于：
SELECT *
FROM products
WHERE (products.category_id, products.price) =
		(SELECT category_id, MAX(price)
		FROM products
		WHERE category_id = 3);

-- 注意：这个例子中的子查询是不可以直接作为一次查询的，因为同时出现了聚合列和非聚合列
-- 解决办法是通过GROUP BY子句明确指定分组依据，让数据库知道按照哪些列的组合来计算聚合结果

SELECT 
  e.name,
  dept_info.dept_name,
  dept_info.location
FROM employees e,
(
  SELECT dept_name, location FROM departments WHERE dept_id = e.dept_id
) AS dept_info;

-- 等价于
SELECT
	e.name,
	d.dept_name,
	d.location
FROM employees e
INNER JOIN departments d
ON e.dept_id = d.dept_id;
```

```sql
-- 列子查询

SELECT * FROM orders
WHERE user_id IN (
  SELECT id FROM users WHERE register_date >= '2023-01-01'
);

-- 与ANY搭配（判断是否大于任意一个值）
SELECT * FROM products
WHERE stock > ANY (
  SELECT stock FROM products WHERE category = 'electronics'
);
```

```sql
-- 表子查询

-- FROM
SELECT t.category, t.avg_price FROM (
  SELECT 
    category, 
    AVG(price) AS avg_price 
  FROM products 
  GROUP BY category
) AS t
WHERE t.avg_price > 100;

-- JOIN
SELECT u.name, o_stats.total_amount
FROM users u
JOIN (
  SELECT user_id, SUM(amount) AS total_amount 
  FROM orders 
  GROUP BY user_id
) AS o_stats 
ON u.id = o_stats.user_id;

SELECT * FROM employees
WHERE (dept_id, job) IN (
  SELECT dept_id, job FROM high_salary_jobs
);
```

```sql
练习：
students:id, `name`, class_id
classes:id
scores:student_id, `subject`, score
-- 写出查询语句，找出数学成绩（Math）大于 80 分的学生姓名
SELECT DISTINCT s.`name`
FROM students s JOIN scores sc
ON s.id = sc.student_id AND sc.`subject` = 'Math' AND sc.score > 80;

-- 写出查询语句，找出没有语文成绩（Chinese）的学生姓名
-- (1)
SELECT students.`name`
FROM students LEFT JOIN (
	SELECT student_id 
    FROM scores
    WHERE `subject` = 'Chinese'
) AS sc
ON students.id = sc.student_id
WHERE student_id IS NULL;
-- (2)
SELECT s.`name`
FROM students s LEFT JOIN scores sc
ON s.id = sc.student_id AND sc.`subject` = 'Chinese'
WHERE sc.student_id IS NULL;
-- 由于scores表本身score就记录了NULL的不认为是没有语文成绩
-- 所以最后一行选择sc.student_id（由于主键是student_id和`subject`）而不是sc.score

-- 写出查询语句，找出比 Alice 的语文成绩高的学生姓名及对应的语文成绩
SELECT s.`name`, sc.score Chinese_score
FROM students s INNER JOIN scores sc
ON s.id = sc.student_id
AND sc.`subject` = 'Chinese'
AND sc.score > (
	SELECT score
    FROM scores
    WHERE student_id = (
		SELECT id
		FROM students
        WHERE `name` = 'Alice'
    )
);

-- 写出查询语句，找出所有至少有一门成绩在 90 分以上的学生所在的班级 ID
SELECT students.class_id
FROM students INNER JOIN scores
ON students.id = scores.student_id
WHERE scores.score > 90
GROUP BY students.class_id;

SELECT DISTINCT students.class_id
FROM students INNER JOIN scores
ON students.id = scores.student_id
WHERE scores.score > 90;

-- 写出查询语句，统计每个班级中语文成绩最高的分数及对应的学生姓名

```

### 无FROM的SELECT语句：

用于直接返回常量（即SELECT后接的是单个值）

```sql
SELECT 'Hello World';  -- 返回字符串常量
SELECT 100 + 200;       -- 返回表达式计算结果（300）
SELECT NOW();           -- 返回当前系统时间（调用系统函数）
SELECT VERSION();       -- 返回数据库版本（调用系统函数）

-- 返回均分
SELECT AVG(score) AS avg_math
FROM scores
WHERE `subject` = 'Math';

-- 扩展
SELECT
  AVG(CASE WHEN `subject` = 'Math' THEN score END) AS avg_math,
  AVG(CASE WHEN `subject` = 'Chinese' THEN score END) AS avg_chinese
FROM scores;
```

### ALL & ANY(SOME):

```sql
-- 表达式 比较运算符 ALL/ANY (返回单列的子查询)
SELECT student_id, score AS math_score
FROM scores
WHERE subject = 'Math'
  AND score > ALL (SELECT score FROM scores WHERE subject = 'Chinese');
-- 选出的是数学成绩大于所有人语文成绩的学生
-- 如果改成ANY或SOME，选出的是数学成绩大于至少一个人的语文成绩的学生
```

### JOIN ON后面接AND/WHERE：

INNER JOIN结果上无区别，LEFT JOIN和RIGHT JOIN有区别，以LEFT JOIN为例，WHERE是在左表不匹配就保留补NULL的情况下再进行筛选

### GROUP BY：

执行阶段位于**筛选原始数据之后、聚合计算和分组后筛选之前**

```sql
-- 题目：找出每个科目中成绩最高的学生姓名、科目及对应分数
SELECT s.name, ms.subject, ms.max_score
FROM (
  SELECT `subject`, MAX(score) AS max_score
  FROM scores
  GROUP BY `subject`
) AS ms
JOIN scores sc ON ms.`subject` = sc.`subject` AND ms.max_score = sc.score
JOIN students s ON sc.student_id = s.id;
```

### DISTINCT：

在展示给用户前的最后一步进行去重（只有各个属性都相等才认为是重复）