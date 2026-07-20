# MongoDB 命令

## 连接与基础

| 命令 | 说明 |
| --- | --- |
| `mongosh` | 本地连接（新版 shell，旧版为 `mongo`） |
| `mongosh "mongodb://user:pass@192.168.1.10:27017/db1"` | 远程连接 |
| `show dbs` | 查看所有数据库 |
| `use db1` | 切换/创建数据库（有数据后才真正创建） |
| `db` | 查看当前数据库 |
| `db.dropDatabase()` | 删除当前库 |
| `show collections` | 查看当前库所有集合 |
| `exit` | 退出 |

## 集合操作

| 命令 | 说明 |
| --- | --- |
| `db.createCollection("user")` | 创建集合 |
| `db.user.drop()` | 删除集合 |
| `db.user.renameCollection("member")` | 重命名集合 |

## 增删改查（CRUD）

```javascript
// 插入
db.user.insertOne({ name: "张三", age: 18, tags: ["java", "mongo"] })
db.user.insertMany([
  { name: "李四", age: 20 },
  { name: "王五", age: 22 }
])

// 查询
db.user.find()                                   // 查全部
db.user.find({ age: 18 })                        // 条件查询
db.user.findOne({ name: "张三" })                 // 查一条
db.user.find({ age: { $gt: 18 } })               // 大于
db.user.find({ age: { $gte: 18, $lt: 30 } })     // 区间
db.user.find({ name: /张/ })                      // 正则模糊
db.user.find({ tags: "java" })                   // 数组包含
db.user.find({ age: { $in: [18, 20] } })         // 在列表中
db.user.find({}, { name: 1, age: 1, _id: 0 })    // 只返回指定字段
db.user.find().sort({ age: -1 }).limit(10)       // 排序 + 限量
db.user.find().skip(20).limit(10)                // 分页（第3页）
db.user.countDocuments({ age: { $gt: 18 } })     // 统计数量
db.user.distinct("age")                          // 去重取值

// 更新
db.user.updateOne(
  { name: "张三" },
  { $set: { age: 19 } }
)
db.user.updateMany(
  { age: { $lt: 18 } },
  { $set: { status: "未成年" } }
)
db.user.updateOne({ name: "张三" }, { $inc: { age: 1 } })     // 数值自增
db.user.updateOne({ name: "张三" }, { $push: { tags: "redis" } }) // 数组追加
db.user.replaceOne({ name: "张三" }, { name: "张三", age: 30 })   // 整体替换

// 删除
db.user.deleteOne({ name: "张三" })
db.user.deleteMany({ age: { $lt: 18 } })
db.user.deleteMany({})                            // 清空集合
```

## 常用查询操作符

| 操作符 | 说明 | 示例 |
| --- | --- | --- |
| `$gt` `$gte` `$lt` `$lte` | 大于 / 大于等于 / 小于 / 小于等于 | `{ age: { $gt: 18 } }` |
| `$eq` `$ne` | 等于 / 不等于 | `{ age: { $ne: 18 } }` |
| `$in` `$nin` | 在 / 不在列表中 | `{ age: { $in: [18, 20] } }` |
| `$and` `$or` | 与 / 或 | `{ $or: [{ age: 18 }, { name: "张三" }] }` |
| `$exists` | 字段是否存在 | `{ email: { $exists: true } }` |
| `$regex` | 正则匹配 | `{ name: { $regex: "^张" } }` |

## 索引

```javascript
db.user.createIndex({ name: 1 })              // 升序索引（-1 降序）
db.user.createIndex({ email: 1 }, { unique: true })  // 唯一索引
db.user.createIndex({ age: 1, name: -1 })     // 复合索引
db.user.getIndexes()                          // 查看索引
db.user.dropIndex("name_1")                   // 删除索引
db.user.find({ name: "张三" }).explain()       // 分析查询计划
```

## 聚合（Aggregation）

```javascript
// 按年龄分组统计人数
db.user.aggregate([
  { $group: { _id: "$age", count: { $sum: 1 } } }
])

// 先过滤再分组再排序
db.user.aggregate([
  { $match: { age: { $gte: 18 } } },
  { $group: { _id: "$age", total: { $sum: 1 }, avgAge: { $avg: "$age" } } },
  { $sort: { total: -1 } },
  { $limit: 5 }
])
```

## 用户与权限

```javascript
// 创建用户并授权
use db1
db.createUser({
  user: "test",
  pwd: "123456",
  roles: [{ role: "readWrite", db: "db1" }]
})

db.auth("test", "123456")       // 认证
db.getUsers()                   // 查看用户
db.dropUser("test")             // 删除用户

// 常用角色：read（只读）、readWrite（读写）、dbAdmin（库管理）、root（超管）
```

## 备份与恢复

```bash
# 备份
mongodump -h 127.0.0.1:27017 -d db1 -o /backup/
mongodump --uri="mongodb://user:pass@host:27017/db1" -o /backup/

# 恢复
mongorestore -h 127.0.0.1:27017 -d db1 /backup/db1/

# 导出 / 导入 JSON
mongoexport -d db1 -c user -o user.json
mongoimport -d db1 -c user user.json
```

## Docker 中操作 MongoDB

```bash
# 进入容器中的 mongosh
docker exec -it mongo mongosh

# 带认证
docker exec -it mongo mongosh -u root -p 123456
```
