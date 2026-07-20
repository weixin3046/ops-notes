# MySQL 命令

## 连接与退出

| 命令 | 说明 |
| --- | --- |
| `mysql -u root -p` | 本地登录（回车后输密码） |
| `mysql -h 192.168.1.10 -P 3306 -u root -p` | 远程登录指定主机和端口 |
| `mysql -u root -p 库名` | 登录并直接进入指定库 |
| `exit` 或 `quit` 或 `\q` | 退出 |
| `mysql -u root -p -e "SQL语句"` | 不进入交互直接执行 SQL |

## 数据库操作

```sql
SHOW DATABASES;                          -- 查看所有库
CREATE DATABASE db1 DEFAULT CHARSET utf8mb4;  -- 建库
USE db1;                                 -- 切换库
DROP DATABASE db1;                       -- 删库（慎用）
SELECT DATABASE();                       -- 查看当前所在库
```

## 表操作

```sql
SHOW TABLES;                             -- 查看所有表
DESC 表名;                               -- 查看表结构
SHOW CREATE TABLE 表名;                  -- 查看建表语句

CREATE TABLE user (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(50) NOT NULL,
  age INT DEFAULT 0,
  create_time DATETIME DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

DROP TABLE 表名;                          -- 删表
TRUNCATE TABLE 表名;                      -- 清空表（快，不可回滚）
RENAME TABLE 旧名 TO 新名;                -- 重命名
```

## 修改表结构（ALTER）

```sql
ALTER TABLE user ADD email VARCHAR(100);            -- 加字段
ALTER TABLE user DROP email;                        -- 删字段
ALTER TABLE user MODIFY name VARCHAR(100);          -- 改字段类型
ALTER TABLE user CHANGE name username VARCHAR(50);  -- 改字段名+类型
ALTER TABLE user ADD INDEX idx_name (name);         -- 加普通索引
ALTER TABLE user ADD UNIQUE uk_email (email);       -- 加唯一索引
ALTER TABLE user DROP INDEX idx_name;               -- 删索引
SHOW INDEX FROM user;                               -- 查看索引
```

## 增删改查（DML）

```sql
-- 插入
INSERT INTO user (name, age) VALUES ('张三', 18);
INSERT INTO user (name, age) VALUES ('李四', 20), ('王五', 22);

-- 查询
SELECT * FROM user;
SELECT name, age FROM user WHERE age > 18 ORDER BY age DESC LIMIT 10;
SELECT * FROM user WHERE name LIKE '张%';
SELECT * FROM user WHERE age BETWEEN 18 AND 30;
SELECT COUNT(*) FROM user;
SELECT age, COUNT(*) FROM user GROUP BY age HAVING COUNT(*) > 1;
SELECT DISTINCT age FROM user;

-- 更新
UPDATE user SET age = 19 WHERE id = 1;

-- 删除
DELETE FROM user WHERE id = 1;
```

## 多表查询

```sql
-- 内连接 / 左连接
SELECT u.name, o.amount
FROM user u
INNER JOIN orders o ON u.id = o.user_id;

SELECT u.name, o.amount
FROM user u
LEFT JOIN orders o ON u.id = o.user_id;

-- 子查询
SELECT * FROM user WHERE id IN (SELECT user_id FROM orders);
```

## 用户与权限

```sql
CREATE USER 'test'@'%' IDENTIFIED BY '123456';        -- 建用户（% 允许远程）
GRANT ALL PRIVILEGES ON db1.* TO 'test'@'%';          -- 授权
GRANT SELECT, INSERT ON db1.* TO 'test'@'%';          -- 部分权限
REVOKE ALL PRIVILEGES ON db1.* FROM 'test'@'%';       -- 收回权限
SHOW GRANTS FOR 'test'@'%';                           -- 查看权限
ALTER USER 'test'@'%' IDENTIFIED BY '新密码';          -- 改密码
DROP USER 'test'@'%';                                 -- 删用户
FLUSH PRIVILEGES;                                     -- 刷新权限
```

## 备份与恢复

```bash
# 备份单个库
mysqldump -u root -p db1 > db1.sql

# 备份所有库
mysqldump -u root -p --all-databases > all.sql

# 只备份表结构（-d）或只备份数据（-t）
mysqldump -u root -p -d db1 > struct.sql

# 恢复
mysql -u root -p db1 < db1.sql
# 或登录后执行
source /path/db1.sql;
```

## 常用管理与排查

```sql
SHOW STATUS;                     -- 服务器状态
SHOW VARIABLES LIKE '%char%';    -- 查看字符集配置
SHOW PROCESSLIST;                -- 查看当前连接/慢查询现场
KILL 进程ID;                     -- 杀掉卡住的连接
SHOW ENGINE INNODB STATUS;       -- InnoDB 引擎状态
EXPLAIN SELECT ...;              -- 分析 SQL 执行计划
```

## Docker 中操作 MySQL

```bash
# 进入容器中的 MySQL
docker exec -it mysql mysql -u root -p

# 备份容器中的库
docker exec mysql mysqldump -u root -p123456 db1 > db1.sql

# 导入
docker exec -i mysql mysql -u root -p123456 db1 < db1.sql
```
