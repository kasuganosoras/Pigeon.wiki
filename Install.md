欢迎使用 Pigeon，这是一个轻量化的留言板系统，当然你也可以把它当成其他东西来用。

本文将会介绍如何安装 Pigeon。

## 环境需求

Pigeon 无需特殊的环境即可安装，通常只需要以下配置

| 软件 | 版本 |
| ---- | ---- |
| PHP | 5.6 及以上 |
| MySQL / Mariadb | 5.7 / 10.3 |

## 开始安装

你可以使用介绍页面的三条命令安装方式：
```bash
git clone https://github.com/kasuganosoras/Pigeon
cd Pigeon/
php install.php
```
## 提示 git 不是内部或外部命令

对于 Windows 系统，如果运行 git 提示不是内部或外部命令，你可以选择：
1. 安装 Git
2. 直接下载 Zip 格式：https://github.com/kasuganosoras/Pigeon/archive/master.zip

下载完成后，解压 Pigeon-master 文件夹里的所有文件到你的网站根目录即可。

## 提示 php 不是内部或外部命令

Windows 下可能在运行最后一步的 `php install.php` 时会出现 php 不是内部或外部命令。

首先确定你已经安装了 PHP，如果已经安装了还是提示这个，以下是解决方法：

1. 打开你的 PHP 安装目录，例如 `D:\Web\php-7.3.0RC5\`
2. 复制目录的路径
3. 右键 "计算机" 或者 "这台电脑"，点击属性
4. 点击左侧的 "高级系统设置"
5. 点击 "环境变量"
6. 点击 "新建"，然后粘贴你复制的路径
7. 点击确定，然后重新打开 cmd 窗口
8. 执行 `php install.php` 安装

更多安装问题，请参考 FAQ 页面

## 手动安装 Pigeon

如果你比较喜欢自己动手安装，或者是因为特殊原因导致无法使用安装程序进行安装的，请看这里。

1. 通过任意途径下载源码内容（git clone 或者直接 [Download Zip](https://github.com/kasuganosoras/Pigeon/archive/master.zip)）
2. 将 Pigeon 源码复制到你的网站目录
3. 打开你的数据库管理软件，新建一个数据库，名字随意
4. 在数据库中运行这个 SQL 脚本：https://pigeon.ssr.wine/install-sql.html
5. 将 `pigeon/config-template.php` 复制一份到 `pigeon/config.php` 然后手动修改它