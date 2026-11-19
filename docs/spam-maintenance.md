# 垃圾信息（spam）词表与黑名单维护手册

本手册说明 Discuz 论坛的拦截词表、邮箱/用户名黑名单的维护方法，供按月观察与应急处置使用。所有数据库操作需在服务器上执行，操作前先备份相关表。

## 一、机制总览

| 载体 | 存储位置 | 作用 | 生效条件 |
| --- | --- | --- | --- |
| 词语过滤 | 表 `cdb_words`（`id`、`admin`、`find`、`replacement`） | 命中 `find` 的帖子按 `replacement` 处理 | 重建 `cache_censor` 缓存 |
| 禁止邮箱 | `cdb_settings` 的 `censoremail` | 注册时拦截指定邮箱后缀，按换行分隔 | 注册时实时读取，无需重建缓存 |
| 禁止用户名 | `cdb_settings` 的 `censoruser` | 注册时拦截指定用户名 | 同上 |

`cdb_words.find` 支持用 `{n}` 表示「最多 n 个字符」，例如 `代{3}开` 会匹配「代开发票」。`replacement` 取特殊值时语义不同：

- `{BANNED}`：直接禁止发布；
- `{MOD}`：转审核队列；
- 其他文本：替换为该文本。

## 二、按月观察流程

1. 汇总本月新出现的垃圾内容样本（后台审核队列、用户举报、搜索引擎收录的页面）。
2. 归类：
   - 新的一次性邮箱域名 → 加入 `censoremail`；
   - 新的关键词组合 → 加入 `cdb_words`；
   - 昵称/用户名模式 → 加入 `censoruser`（谨慎使用，避免误伤正常用户名）。
3. 词条尽量用最短的确定性片段，并配合 `{n}` 通配，避免把正常词误判。
4. 先在测试库验证命中范围，再上生产。

## 三、幂等 SQL 模板

以下模板可重复执行，不会产生重复行。执行前把 `:admin` 替换为操作人标识，`find` 按实际词条替换。

```sql
-- 新增或更新一个过滤词（find 唯一时更新 replacement）
INSERT INTO cdb_words (admin, find, replacement)
SELECT :admin, :find, :replacement
WHERE NOT EXISTS (SELECT 1 FROM cdb_words WHERE find = :find);

UPDATE cdb_words SET admin = :admin, replacement = :replacement WHERE find = :find;

-- 追加一个禁止邮箱后缀（先读取现有值再写回，避免覆盖）
UPDATE cdb_settings
SET value = CONCAT(value, IF(value = '', '', '\r\n'), :domain)
WHERE variable = 'censoremail'
  AND NOT FIND_IN_SET(:domain, REPLACE(value, '\r\n', ','));
```

> 提示：`censoremail` 在 `register.php` 中以 `\r\n` 分隔、按后缀匹配。写入时保持原有换行格式。

## 四、缓存重建

`cdb_words` 的修改不会立即生效，需重建 `cache_censor`：

1. 后台 → 工具 → 更新缓存（勾选「词语过滤」）；
2. 或删除 `forumdata/cache/cache_censor.php` 后访问任意页面触发重建；
3. 重建后确认文件 mtime 已更新。

`censoremail` / `censoruser` 属于 `cdb_settings`，注册时实时读取，无需重建。

## 五、验证与回滚

- 验证：用测试账号发一条含新词的内容，确认被禁止/转审/替换；用被拦截的邮箱后缀走一次注册流程（不提交）。
- 回滚：`DELETE FROM cdb_words WHERE find = :find;`（或恢复备份），随后重建缓存。

## 六、注意事项

- 每次操作记录时间、词条、操作人，便于复盘误伤。
- 避免单字或常见词入库（如「发票」本身），应配合上下文片段。
- 邮箱黑名单只拦后缀，不要写入完整邮箱地址。
- 与 `cdb_settings` 的其他反垃圾配置（注册验证、发帖间隔、验证码）配合使用，词表不是唯一防线。
