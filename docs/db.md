# Db 使用手册与示例

运行示例：`/lab/plugin/entry/db`。源码：[PluginController.php](../samples/app/Lab/PluginController.php)。示例使用真实 MySQL，在同一连接上切到 `information_schema`，通过绑定参数执行只读 SELECT，在 `finally` 中切回默认库，并在事务结束时 rollback。没有服务配置时显示配置提示，不返回模拟查询结果。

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
if (!$db->begin()) throw new RuntimeException('Transaction failed');
try {
    $rows = $db->query('SELECT ? AS example_value, 1 + 1 AS calculation', [$message]);
    if ($rows === false) throw new RuntimeException('Query failed');
} finally {
    $db->rollback();
}
```

业务写入事务通常在所有步骤成功后调用 `commit()`；任一步失败则 rollback。检查返回值，捕获应用异常；底层连接或查询失败也可能产生 PHP 警告，需由应用错误策略记录。不要将 SQL、驱动原始错误或凭据直接输出给访客。

`query()` 对有结果列的查询返回行数组；INSERT / REPLACE 返回最后插入 ID；其他无结果列语句返回受影响行数；失败返回 false。用 `=== false` 区分失败和合法的空数组或 0。

## 切换数据库

6.8.1 起，连接成功后，调用 `useDb($database)` 切换当前连接使用的数据库：

```php
try {
    $selected = $db->useDb('information_schema');
    if ($selected === false) {
        throw new RuntimeException('Database switch failed');
    }
    $rows = $selected->query('SELECT DATABASE() AS current_database');
    if ($rows === false) throw new RuntimeException('Query failed');
} finally {
    if (!$db->useDefaultDb()) {
        throw new RuntimeException('Default database switch failed');
    }
}
```

此方法在当前 MySQL 连接上执行 `USE`，自动转义数据库名，成功返回当前实例 `$this`，支持链式调用；失败返回 `false` 并沿用 `query()` 的警告及错误信息机制，可通过 `$db->error()` 查看错误。目标数据库须已存在且当前账号有访问权限；后续未指定库名的表操作使用切换后的数据库。

`useDefaultDb()` 切回当前连接成功初始化时配置的 `database`，同样成功返回 `$this`、失败返回 `false`，并复用当前连接。`useDb()` 不会改变默认库；再次通过 `init()`、`setConfig()` 或 `useConfig()` 成功初始化连接后，默认库随新配置更新。未成功初始化连接或未配置默认库时，`useDefaultDb()` 返回 `false`，不执行 SQL。

`isDefaultDb()` 只比较类内记录的当前库名和默认库名，返回布尔值，不执行 SQL。成功初始化时记录默认库；`useDb()`、`useDefaultDb()` 及其旧名别名仅在切换成功后更新当前库记录，切换失败保持原值。未成功初始化、未配置默认库或 withDb 还原失败已停用时返回 `false`。

库名按配置或调用时传入的名称严格比较，大小写不同视为不同名称，不采用 MySQL 返回的规范化名称。请统一使用 `useDb()` / `useDefaultDb()` 切库；通过 `query()` 或 `execute()` 直接执行 `USE` 不会更新记录，此时 `isDefaultDb()` 不反映实际连接状态。

PHP 对象直接 `return $this` 即可返回同一实例，无需引用返回 `&`。切换可能失败，连续调用前应检查返回值，如上例所示。

旧方法 `use($database)`、`useDefault()` 保留为兼容别名，分别委托给 `useDb()`、`useDefaultDb()`，继续返回 `true` / `false`；旧代码的严格布尔判断仍可使用。

### 回调切库

6.8.2 起，`withDb(string $database, callable $callback)` 在原连接上切库，把同一 `Db` 实例传入同步回调，回调结束后统一恢复初始化默认库。正常返回、提前 return、回调异常及切库异常均先尝试还原；成功还原后才返回回调结果或传播原异常。回调结果原样保留，包含 false、null、0 和空数组；这些值不会被框架解释为业务失败。

```php
$rows = $db->withDb('information_schema', static function ($db_information) {
    $rows = $db_information->query('SELECT DATABASE() AS current_database');
    if ($rows === false) {
        throw new RuntimeException('Query failed');
    }
    return $rows;
});
// 默认库已经恢复；$db_information只在回调内使用。
```

- 入口必须已成功初始化且当前为默认库；嵌套 withDb 调用会抛 LogicException，即使目标仍是默认库也拒绝。回调只能使用传入连接，不重新取连接或手动切库，不将连接返回、保存或留给延迟回调。
- 事务由调用方在作用域外 begin/commit/rollback；withDb 本身不管理事务、不新建或重连。作用域内调用 begin/commit/rollback 或 init/setConfig/useConfig 重建连接会被拒绝。不要通过原始 SQL 绕过这些限制；该接口不解析或沙箱化任意 SQL。
- 回调须同步完成全部数据库操作，不用 Generator、Fiber、协程调度或异步任务把操作推迟到返回后；连接不可并发共享。回调参数只是同一对象的局部别名，并非隔离或固定绑定目标库的代理。
- 每次退出均显式调用 useDefaultDb，不只依据类内当前库记录；还原失败抛 RuntimeException 并永久停用该实例。此后 query/execute、表操作、切库、begin/commit、init 和再次 withDb 均拒绝执行；isDefaultDb 返回 false。rollback 仍允许，调用方应回滚原事务并从自己的工厂/缓存移除该实例，新请求另取新连接。
- 回调和还原同时失败时，向外抛出还原失败异常，原回调 Throwable 保留在 getPrevious()；只有还原失败时保留其原因。异常不拼入库名、SQL或凭据，底层警告及原错误查询协议仍保留；输出日志仍须遵循应用的脱敏规则。

使用此接口需安装 6.8.2 或更高版本。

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
