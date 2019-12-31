[**Trod**](https://github.com/at7h/trod) 是本人利用业余时间开发的一个的低级别的简单异步([asyncio](https://docs.python.org/3.7/library/asyncio.html)) Python ORM (👉[项目仓库](https://github.com/at7h/trod))。

它可以在你的异步应用中帮助你轻松的构建出富有表达力的常用 SQL 语句，你只需以友好的对象化 API 来操作数据，而不用关心 SQL 语句编写、数据处理等细节。适合于业务逻辑结构较简单有一定并发量的场景，目前仅支持 MySQL，且不支持表关系操作。

> 请注意：异步编程并不完全意味着可以使你的应用变快，而且有可能会使你的应用变得复杂。

[Trod](https://github.com/at7h/trod) **主要**由以下三个模块构成：

- `model` 模块实现了 `Model` 类型以及其相关操作的 API
- `db` 模块主要用于创建并维护一个全局的数据库连接池并提供执行 SQL 语句获取数据的相关 API
- `types` 模块提供了用于模型声明的所有可用类型(field, index, fun 等)及逻辑运算表达的支持。

使用 [trod](https://github.com/at7h/trod) 时第一步通常需要引入 `Trod` 类并实例化一个全局变量，假设(通常)其称为 `db`:

```py
from trod import Trod

db = Trod()
```

`db` 是一个全局单例对象，下面的介绍中我们将多次使用到它。

# 模型声明

使用 [trod](https://github.com/at7h/trod) 声明模型很简单，只需从 `db.Model` 继承即可，其概念类似于 [SQLAlchemy](https://www.sqlalchemy.org/)，[Django ORM](https://github.com/django/django), [Peewee](https://github.com/coleifer/peewee) 等中的 model 类。

下面给出几个模型声明的简单的例子：

```py
class Person(db.Model):
    id = types.BigAuto()
    name = types.VarChar(length=45, null=False)

class User(Person):
    email = types.Email(default='')
    password = types.VarChar(length=100, null=False)
    create_at = types.Timestamp(default=types.ON_CREATE)

    class Meta:
        indexes = [types.K('idx_ep', ['email', 'password'])]

class Employee(Person):
    department = types.Smallint()
    salary = types.Float(default=0)

class Post(db.Model):
    id = types.Auto(comment='auto increment pk')
    title = types.VarChar(length=100)
    content = types.Text(encoding=types.ENCODING.utf8mb4)
    author = types.Int(default=0)
    create_at = types.Timestamp(default=types.ON_CREATE)
    update_at = types.Timestamp(default=types.ON_UPDATE)

    class Meta:
        indexes = [
            types.K('idx_title', 'title'),
            types.K('idx_author', 'author'),
        ]
```

内部类 `Meta` 可用于指定 `db_name`, `table_name`, `indexes`, `charset`, `comment` 等
`Table` 的元属性。

```py
class Meta:
    db = 'db_name'
    name = 'table_name'
    indexes = []
    charset = types.ENCODING.utf8mb4
    comment = 'table comment'
```

其中 `table_name` 默认为 model 类名的 [snake_case](https://en.wikipedia.org/wiki/Snake_case) 风格名称，
`charset` 默认为 utf8。

# 建立连接

前面的模型声明只是定义了模型与真实表结构的映射关系，并非实际在数据库中创建了这些表结构。下面我们需要使用 [trod](https://github.com/at7h/trod) 来与数据库建立连接，这里我们创建一个 MySQL 的数据库实例：

```py
>>> await db.bind('mysql://user:pwd@localhost:3306/trod')
```

或者：

```py
>>> await db.bind(user='user', password='pwd', db='trod')
```

`bind` 接口实际上为我们创建了一个数据库连接池：

```py
>>> db.state
{'minsize': 1, 'maxsize': 15, 'size': 1, 'freesize': 1}
```

当然我们可以通过 `bind` 提供的关键字参数来自定义设置，详见 [trod.db.Pool](https://github.com/at7h/trod/blob/master/trod/db/_impl.py#L247) 类。例如：

```py
>>> await db.bind('mysql://user:pwd@127.0.0.1:3306/db', echo=True, maxsize=10)
```

已经创建的连接池对象将是一个全局的单例对象，也就是说如果你已经为你的应用程序调用 `bind` 接口绑定了数据库，在此之前如果你没有使用 `unbind` 接口进行解绑，你将不能再继续使用 `bind` 接口再次绑定另一个数据库，否则你将会得到一个 `trod.err.DuplicateBinding` 错误。

如果你需要显式地断开与数据库的连接，关闭连接池，可以使用 `unbind` 函数。

```py
>>> await db.unbind()
```

# 建表

与数据库建立了连接之后，我们就可以在数据库创建我们的表了：

```py
>>> await db.create_tables([User, Employee, Post])
```

在应用项目中，我们通常将所有的模型声明单独放在一个模块中，在此假设模块名为 `models`，则可以使用 `create_all` 为模块中所有的 model 创建表：

```py
>>> from your.application import models
>>> await db.create_all(models)
```

# 数据操作

[Trod](https://github.com/at7h/trod) 提供了基本的操作数据库中数据的功能，支持丰富的可组合的运算表达，你可以轻松的完成富有表达力的 queries，以实现通过对象化的 API 来构建你想要的 SQL 语句(DML 和 DQL)的能力。

下面示例下基本的增删改查的操作。

## 增

使用 [trod](https://github.com/at7h/trod) 你可以有多种插入数据的方式选择，我们从创建一个 User 对象开始:

```py
user = User(name='at7h', password='1111')
print(user.name, user.password)  # at7h, 1111
# Now user.id is None, because it is not saved to the database
assert user.id is None
```

此时的 user 仅是内存中的一个对象，你需要通过 `save` 方法持久化到数据库中：

```py
user_id = await user.save()
assert user_id == user.id == 1
```

我们可以修改它，并保存更改：

```py
user.name = 'at8h'
user.email = 'g@at7h.com'
user_id = await user.save()
assert user_id == user.id == 1
```

>请注意： 目前 `save` 操作是通过 MySQL `REPLACE` 语句实现，其根据对象的 PRIMARY KEY 属性或 UNIQUE KEY 属性的值来决定是否插入新行，请谨慎使用！该实现计划在后续版本中优化。

推荐使用下面几种方式来插入数据。

方法 `add`, `madd` 可以用来添加单条或多条数据，它们是 `insert`, `minsert` 的简单快捷方式：

```py
user_id = await User.add(name='bobo', password='2222')
# Or: user_id = await User.add({'name': 'bobo', 'password': '2222'})
print(user_id)  # 2

users = [{'name': 'mingz', 'password': '3333'},
         {'name': 'xy69z', 'password': '4444'}]
# Or using user object list:
# users = [User(name='mingz', password='3333'),
#          User(name='xy69z', password='4444')]
count = await User.madd(users)
print(count)  # 2
```

方法 `insert` 和 `minsert` 是最正确的数据插入姿势，它们可以胜任多种形式，它们将返回一个 `Insert` 对象，要执行此操作，请不要忘了写 `do()` 哦 😉：

```py
ret = await User.insert(name='poper', password='5555').do()
# Or: ret = await User.insert({'name': 'bingo', 'password': '8888'}).do()
assert ret.affected == 1
assert ret.last_id == 5
print(ret)  # (1, 5)

# Inserting multiple
employees = [
    {'name': 'at7h', 'department': 1},
    {'name': 'bobo', 'department': 2},
]
ret = await Employee.minsert(employees).do()
print(ret)  # (2, 1)

# Specify row tuples columns the tuple values correspond to
posts = [
    ('post1', 1),
    ('post2', 2),
]
ret = await Post.minsert(
    posts, columns=[Post.title, Post.author]
).do()
print(ret)  # (2, 1)
```

使用 `insert_from` 支持表间数据填充：

```py
select = User.select(User.name).where(User.id.in_([3, 4, 5]))
ret = await Employee.insert_from(select, [Employee.name]).do()
print(ret)  # (3, 3)
```

## 查

[Trod](https://github.com/at7h/trod) 也有多种获取数据的方式选择，如简单获取单条数据可以使用 `get` 方法：

```py
# By id
user = await User.get(1)
assert isinstance(user, User)
print(user.id, user.name, user.password)  # 1, at7h, 1111

# Or by query
assert (await User.get(User.name == user.name)) == user
```

获取多条数据可以使用 `mget` 方法：

```py
# By id list
uid_list = [1, 2, 3]
users = await User.mget(uid_list)
print(users.count)  # 3
print(users)  # [<User object> at 1, <User object> at 2, <User object> at 3]
# Specify columns
users = await User.mget(uid_list, columns=[User.id, User.name])
assert users[0].password is None

# Or by query
users = await User.mget((User.id < 2) | (User.name == 'mingz'))
print(users)  # [<User object> at 1, <User object> at 3]
```

同样的，方法 `get` 和 `mget` 也是 `select` 的简单快捷版本，其只适合于已知主键或查询条件比较简单的场景，更多的时候我们还是需要使用 `select`。

**使用 `select` 方法你可以以对象化 API 的方式轻松的构造你的 DQL，其查询支持丰富的可组合的条件表达式。**

```py
users = await User.select().order_by(
    User.id.desc()
).limit(3).offset(2).all()
print(users) # [<User object> at 5, <User object> at 4, <User object> at 3]
```

>方法 `all()` 以及下面提到的 `get()`, `first()`, `rows()`, `paginate()` 等方法类似于上面提到的 `do()`，
>用于驱动执行此次查询，不要忘了哦。

比如我需要确定有没有使用 gmail 邮箱的用户：

```py
is_exist = await User.select().where(
    User.email.endswith('gmail.com')
).exist()
print(is_exist)  # False
```

比如我想知道 2019 年 7 月以来共新增了多少用户：

```py
user_count = await User.select().where(
    User.create_at > datetime(2019, 7, 1)
).count()
print(user_count)  # 4
```

再比如我们需要分页的获取今年写了 Python(title) 相关文章的用户：

```py
users = await User.select().where(
    User.id.in_(
        Post.select(Post.author).where(
            Post.update_at > datetime(2019, 1, 1),
            Post.title.contains('Python')
        ).order_by(
            Post.update_at.desc()
        )
    )
).paginate(1, 10)
print(users)  # [<User object> at 1]
```

再比如我们想知道每个用户都写了多少篇文章：

```py
from trod import types, JOINTYPE

user_posts = await User.select(
    User.name, types.F.COUNT(types.SQL('1')).as_('posts')
).join(
    Post, JOINTYPE.LEFT, on=(User.id == Post.author)
).group_by(
    User.name
).rows(100)
print(user_posts)  # [{'name': 'at7h', 'posts': 1}]
```

如上所示，我们可以通过 `types.F` 来使用 SQL 函数，比如我需要计算出每个月所有雇员薪资的总和：

```py
salary_sum = await Employee.select(
    types.F.SUM(Employee.salary).as_('salary_sum')
).scalar()
print(salary_sum)  # 30000.0
```

## 改

接下来，让我们尝试对数据库中的数据做一些修改操作。

比如你要更改某一位雇员的薪资 😋：

```py
ret = await Employee.update(salary=20000).where(
    Employee.name == 'at7h'
).do()
print(ret.affected)  # 1
```

或者，整体涨工资啦 👏：

```py
ret = await Employee.update(
    salary=Employee.salary + 1000
).where(
    (Employee.department.in_([1, 2])) | (Employee.name == 'at7h')
).do()
```

## 删

最后我们来尝试删除表中的数据。

第一种方式，你可以使用 model 对象的 `remove` 方法来删除它对应于数据库中这一行的数据：

```py
user = User(name='at7h', password='1111')
await user.save()
user = await User.get(user_id)
print(user.id)  # 1
await user.remove()
user = await User.get(user_id)
print(user)  # None
```

另一种更为通常的方式是使用 `delete` 方法：

```py
ret = await Post.delete().where(
    Post.create_at < datetime(2010, 1, 1)
).limit(
    100
).do()
```

>请注意： 不要忘记写 where 哦，是不是整个表都不想要了 😟？

## Replace

最后，[trod](https://github.com/at7h/trod) 支持 MySQL `REPLACE` 语句，提供了 `replace` 和 `mreplace` 两个方法，其用法与 `insert` 和 `minsert` 类似。当然，在使用它们之前你需要了解 MySQL `REPLACE` 语句的工作原理。

# 补充几点

## Model Iteration

[Trod](https://github.com/at7h/trod) 中的 `Model` 和 `Select` 都支持迭代，[trod](https://github.com/at7h/trod) 会自动帮你处理分页问题，以避免频繁的 IO 请求和过大的数据量获取。

```py
async for post in Post:
    print(post)
# <Post object> at 1
# <Post object> at 2
# <Post object> at 3
# <Post object> at 4

users = User.select().where(User.id < 5).order_by(User.id.desc())
async for user in users:
    print(user)
# <User object> at 4
# <User object> at 3
# <User object> at 2
# <User object> at 1
```

## Row Type

当你使用 `select` 获取数据时，[trod](https://github.com/at7h/trod) 默认会将行数据包装成为对应的 model 对象，但是，当你使用了 `types.F` 函数和 `join` 时可能会放弃加载到 model 对象而使用原始的 `trod.util.tdict` 字典。当然你也可以通过 `wrap` 参数来显式使用字典类型的 row type。**在大型项目中，这可能会显著提高速度并减少内存的使用。**

```py
users = await User.select(User.id, User.name).limit(2).all(wrap=False)
print(users)  # [{'id': 1, 'name': 'at7h'}, {'id': 2, 'name': 'bobo'}]
assert users[0].name == 'at7h'

employee = await Employee.select().order_by(
    Employee.salary.desc()
).first(False)
print(employee)
# {'id': 1, 'name': 'at7h', 'department': 1, 'salary': 15000.0}
```

## SQL

在 [trod](https://github.com/at7h/trod) 中，你可以很方便的查看执行的 SQL 语句。

第一种方式是，在你通过 `db.bind` 绑定数据库时，你可以通过将参数 `echo` 设置为 `True`，这样你将在日志中看到执行过的所有 SQL 语句。

第二种方式主要是方便学习和调试，你可以使用 `repr` 函数(或在 REPR 环境中)和 `str` 函数来查看 `Insert`, `Update`, `Select` 等对象，我们拿上面的示例来举个例子：

```py
>>> q1 = Employee.update(
...     salary=Employee.salary + 1000
... ).where(
...    (Employee.department.in_([1, 2])) | (Employee.name == 'at7h')
... )
>>> q1
Query(UPDATE `employee` SET `salary` = (`salary` + %s) WHERE ((`department` IN %s) OR (`name` = %s)); % ((1000.0,), (1, 2), 'at7h'))

>>> q2 = User.select(
...     User.name, types.F.COUNT(types.SQL('1')).as_('posts')
... ).join(
...     Post, JOINTYPE.LEFT, on=(User.id == Post.author)
... ).group_by(
...     User.name
... )
>>> print(q2)
SELECT `t1`.`name`, COUNT(1) AS `posts` FROM `user` AS `t1` LEFT JOIN `post` AS `t2` ON (`t1`.`id` = `t2`.`author`) GROUP BY `t1`.`name`; % ()
```

👋

至此，本篇上手指南就到此结束，感兴趣的同学可以关注后续的使用文档。

**十分欢迎大家的使用，问题可随时与我交流或到 [项目仓库](https://github.com/at7h/trod) 反馈，欢迎以任何形式提出任何问题或建议。**

感谢 🤝
