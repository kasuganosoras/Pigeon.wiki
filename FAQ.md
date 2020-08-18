本页面列举了一些 Pigeon 的常见问题。如果这里没有你想问的问题，请通过 Issues 提出。

如果是与本程序无关的问题，例如 MySQL 不支持 InnoDB 等，请尽量使用搜索引擎解决。

> __mysql access denied for user 'root'@'localhost'__

这个问题通常是由于数据库配置错误造成的，请检查你的数据库账号密码是否正确，对应的账号是否有权限访问数据库等。

----

> __安装完后数据库里没有数据表__

请尝试手动运行 SQL 安装：https://pigeon.ssr.wine/install-sql.html

执行上面的 SQL 之后，再自己注册个账号就可以了，注册完后手动修改数据库 users > 你的用户名 > permission 为 `root`。

----

> __mysqli_fetch_array() expects parameter 1 to be mysqli_result, boolean given in ...__

请检查数据表结构是否完整，数据库配置是否正确，如果问题依旧存在，请通过 Issues 反馈，并提供报错的内容。

----

> __注册时出现 Undefined variable needVerify__

请将 Pigeon 升级到 1.0.163 版本。

----

> __命令行运行安装程序时出现乱码__

请先输入 `chcp 65001` 切换至 UTF-8 编码