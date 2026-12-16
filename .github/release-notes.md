## Discuz! 4.1.3

本版本包含稳定性修复与安装向导恢复，主要解决生产日志中的高频 PHP 8.5 报错，并补回可用的全新安装流程。

### 修复

- **重复定义 `CURSCRIPT`**：`redirect.php` 与 `viewthread.php` 都会定义 `CURSCRIPT`，经站内跳转访问主题时会触发 PHP 8.5 警告（PHP 9 将升级为错误）。现在仅在常量未定义时设置，消除约 28 万条、占运行日志 48% 的告警。
- **团队统计空版主崩溃**：`stats.php` 的团队统计对无版主版块执行 `count(null)`，在 PHP 8 下抛出 TypeError，导致统计页 Fatal（约 7.2 万次，每次附带 4 行堆栈）。已改为空版主时按 0 处理。
- **浮动广告脚本兼容 CSP**：`include/floatadv.js` 不再使用 `eval` 解析广告坐标，改为安全解析 `document.body.clientWidth/clientHeight ± 数字` 表达式。
- **界面版本号**：`include/common.inc.php` 现在始终从 `discuz_version.php` 同步 `$version`，页头、页脚和后台不会再显示缓存中的旧版本号。

### 安装向导

- 恢复并移植原版 `install.php`：支持语言选择、数据库配置、环境检查、管理员创建与 SQL 自动导入，已适配 PHP 8.5。
- 新增 `config.inc.php.dist` 配置模板；安装器自动生成 `config.inc.php`。
- 安装成功页与后台首页会提醒用户手动删除 `install.php`，不再自动删除。

### 安装包说明

`discuz-4.1.3.tar.gz` 是完整代码包，可直接覆盖论坛目录。**不包含**：

- `config.inc.php`（你的数据库配置）
- `forumdata/cache/`、`forumdata/templates/`（生成缓存与编译模板）
- `forumdata/*.php` 日志与 `attachments/`

升级前请先备份，并避免覆盖上述运行数据。

### 数据库

- 生产库**无需结构变更**：表清单与 4.1.0 一致。

### 升级提示

- 无需重新登录；本版本未修改认证与会话逻辑。
- 升级后如需修正界面版本显示，重新生成一次缓存即可；`common.inc.php` 已做兜底。
- 完整变更见仓库中的 `CHANGELOG.md`。
