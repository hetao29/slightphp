# Db 使用手册与示例

运行示例：`/lab/plugin/entry/db`。源码：[PluginController.php](../samples/app/Lab/PluginController.php)。示例使用真实 MySQL，通过 `withDb()` 在同一连接上切到 `information_schema`，执行绑定参数的只读 SELECT，再自动还原默认库。事务回调返回 `false` 触发回滚，随后用 `SELECT DATABASE()` 验证还原结果。没有服务配置时显示配置提示，不返回模拟查询结果。

切库使用 `withDb()`。事务可使用 `withTransaction()`，也可使用 6.9.1 恢复的[手动事务](#手动事务)接口。旧应用请参阅[迁移说明](../CHANGELOG.md#数据库切换与默认库)。

## 准备服务

应用声明 `ext-pdo`、`ext-pdo_mysql` 并安装对应 PHP 扩展，准备一个独立的 MySQL 示例库及可连接的账号。当前适配器按 MySQL 构造 DSN，不能只改 engine 名称就连接 SQLite 或 PostgreSQL。

复制 [services.example.json](../samples/config/services.example.json) 为 `samples/config/services.local.json`，填写 db 段并将 enabled 改为 true。文件位于 Web 根目录之外，已被 Git 忽略。也可通过 PHP 服务的 `SLIGHTPHP_SAMPLE_SERVICES` 环境变量指定另一个私有 JSON 文件的绝对路径。不要在可公开访问的文件或提交中存储凭据。

## 连接、绑定与事务

```php
use SlightPHP\Db;

$db = new Db();
$connected = $db->init([
    'engine' => 'pdo_mysql', 'host' => '127.0.0.1', 'port' => 3306,
    'database' => 'slightphp_sample', 'user' => 'sample_reader',
    'password' => $privatePassword, 'charset' => 'utf8mb4', 'persistent' => false,
]);
if (!$connected) throw new RuntimeException('Connection failed');
$rows = $db->query('SELECT ? AS example_value, 1 + 1 AS calculation', [$message]);
if ($rows === false) throw new RuntimeException('Query failed');
```

底层连接或查询失败可能产生 PHP 警告，需由应用错误策略记录。不要将 SQL、驱动原始错误或凭据直接输出给访客。

`query()` 对有结果列的查询返回行数组；INSERT / REPLACE 返回最后插入 ID；其他无结果列语句返回受影响行数；失败返回 false。用 `=== false` 区分失败和合法的空数组或 0。

### 回调事务

`withTransaction(callable $callback)` 在原连接上开始一次事务。回调严格返回 `false` 或抛出异常时回滚，返回其他值（包括 `0`、空数组和 `null`）时尝试提交。回调漏写 return 也会返回 null，所以必须显式检查每次数据库操作的结果。

```php
$affected = $db->withTransaction(static function ($db) use ($id, $changes, $tags) {
    $rows = $db->update('article', ['id' => $id], $changes);
    if ($rows === false || replaceTags($db, $id, $tags) === false) {
        return false;
    }
    return $rows;
});
```

- 事务未能开始并返回 `false` 时，不执行回调或回滚。回调返回 `false` 时，回滚成功后返回 `false`。回调抛出的异常在清理成功后原样传播。
- 提交返回 false 时抛出 RuntimeException。提交异常后也会尝试回滚，但无法据此判断服务端是否已提交。框架不自动重试，调用方应按原业务标识核对。回滚失败时实例停用，调用方须丢弃连接。
- 回调只同步使用传入的连接。不允许嵌套事务、手动提交或回滚、重新建连。不要绕过接口执行事务控制 SQL、隐式提交的 DDL 或延迟执行的生成器。通知和缓存失效在确认提交后再处理。

### 连接复用

6.9.2 起，连接工厂在复用实例前可调用 `$db->isBroken()`。若 `withDb()` 还原默认库失败，或 `withTransaction()` 回滚失败，实例永久停用，此方法返回 `true`。业务回调失败但清理成功时，实例仍可复用。

该方法仅读取本地标记，不发送 SQL，也不检测网络是否可达。原事务结束后再为后续操作获取新连接，不在事务中重连或重放请求。提交结果仍需独立核实。

### 手动事务

使用 `begin()` 开启事务，由调用方检查每步结果并执行 `commit()` 或 `rollback()`。三个方法返回布尔值，驱动异常会原样传出。

手动事务中可顺序调用 `withDb()`，每次还原默认库后再由外层决定是否提交。若还原失败，外层仍可回滚，但必须丢弃该连接。

在 `withTransaction()` 或 `withDb()` 回调内调用 `begin()`、`commit()`、`rollback()` 均会抛出 `LogicException`，即使通过同一实例的其他变量调用也一样。使用 `withTransaction()` 时，回调可返回 `false` 或抛出异常来触发回滚。

## 切换数据库

### 回调切库

`withDb(string $database, callable $callback)` 在同一 MySQL 连接上临时选择目标库，把当前 `Db` 实例传给同步回调。框架按单个标识符转义库名，目标库应由应用指定，当前账号须有访问权限。

```php
$rows = $db->withDb('information_schema', static function ($scoped) {
    return $scoped->query('SELECT DATABASE() AS current_database');
});
if ($rows === false) throw new RuntimeException('Query failed');
// 此处已恢复初始化连接时配置的默认库。
```

- 必须先成功连接并配置非空的 `database`。未配置默认库时可以执行普通事务，但调用 `withDb()` 会抛出 `LogicException`。
- 每次退出都显式执行 `USE` 还原默认库，即使切库时报错、回调提前返回或抛出异常。切库失败时不执行回调。还原成功后原样返回回调结果或传播原异常。
- 还原失败会抛出 `RuntimeException` 并永久停用该实例，调用方须丢弃连接。若回调也抛出异常，`getPrevious()` 保留回调异常。
- 不能嵌套 `withDb()`，也不能在其回调中管理事务或重建连接。`Db` 实例不可克隆。请同步使用回调参数，不要并发共享连接，也不要通过原始 SQL 执行 `USE` 或事务控制命令。框架不解析任意 SQL 来管理这些操作。

### 事务内切库

把 `withTransaction()` 放在外层，可以顺序调用多次 `withDb()`。每个切库回调结束后都恢复默认库。要让一步操作的失败触发回滚，需要把 `false` 传递到事务回调的返回值。

```php
$ok = $db->withTransaction(static function ($tx) use ($order, $log) {
    $id = $tx->withDb('tenant1', static fn($db) => $db->insert('orders', $order));
    if ($id === false) return false;

    return $tx->withDb('tenant2', static fn($db) => $db->insert('logs', $log)) !== false;
});
```

即使事务回调捕获了 `withDb()` 的还原异常，框架仍会回滚并抛出要求丢弃连接的异常。回滚本身失败时，回滚异常的 `getPrevious()` 会保留还原异常。

## 表操作

```php
$id = $db->insert('sample_tasks', ['title' => 'read docs', 'done' => 0]);
$row = $db->selectOne('sample_tasks', ['id' => $id]);
$changed = $db->update('sample_tasks', ['id' => $id], ['done' => 1]);
$deleted = $db->delete('sample_tasks', ['id' => $id]);

$db->setPage(1);
$db->setLimit(20);
$db->setCount(true);
$rows = $db->select('sample_tasks', ['done' => 0], '*', '', 'id DESC');
```

上例需要应用自行创建 `sample_tasks` 表，在线实验不执行这些写入。表名、字段名、排序和 SQL 片段只从应用固定列表选择；占位符只能绑定值，不能安全替换标识符。分页及条件构建详情见 [API 参考](index.html#SlightPHP\Db) 和[完整示例](samples.md)。

## 验证结果

输入包含单引号的消息，结果 example_value 应完整保持原文，calculation 为 2，current_database 为 `information_schema`；default_restored 为 true，transaction 显示 rollback。结果不输出私有配置中的默认库名。未启用服务时按钮禁用；启用但连接或切库失败时显示失败提示，不显示成功数据或私有配置。
