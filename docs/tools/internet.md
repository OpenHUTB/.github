# 访问加速

参考其中的一个链接进行科学上网的订阅和环境配置：[链接1](https://www.starlinkcloud.cc/#/register?code=Ob4iMh8u) 、[链接2](https://stellar.dog/signup?c=vyhcgy)  、[链接3](https://st2.hosbb.com/#/register?code=8l6ICkpN) 。
比如使用Clash，首先在`配置`页面下根据订阅链接进行下载，然后在`常规`页面开启`系统代理`，最后测试是否可以正常科学上网（有些支持在客户端中登录账户即可使用）。并确认代理的端口（比如10090）。

```shell
# 设置代理
git config --global http.proxy 127.0.0.1:10090
git config --global https.proxy 127.0.0.1:10090
# 查看当前的代理设置
git config --global --get http.proxy
git config --global --get https.proxy
# 取消全局代理设置
git config --global --unset http.proxy
git config --global --unset https.proxy
```

### Steamapp 加速

[下载地址](https://steampp.net/) 。定制软件启动的特性：

以下配置文件定位方法已在 Windows 11 25H2、Watt Toolkit（Steam++）3.1.0 上验证。配置文件目录可能与软件安装目录不同，即使软件安装在其他盘，也可以先尝试以下方法。

按 `Win + R`，输入 `cmd` 并按回车，打开命令提示符。分别执行以下命令：


```bat
explorer "%LOCALAPPDATA%\Steam++\Settings"
explorer "%LOCALAPPDATA%\Steam++\Plugins\Accelerator\Settings"
```

第一条命令打开的文件夹中包含 `UISettings.json`，第二条命令打开的文件夹中包含 `ProxySettings.json`。

修改前，请从系统托盘完全退出 Steam++。使用记事本打开原文件，找到下面的字段，只修改对应的值，保留其他内容和原有的行末逗号，不要用示例替换整个文件。

- 默认启动加速页面：

  在 `UISettings.json` 中找到 `StartDefaultPageName`，将其值改为 `"Accelerator-CommunityFix"`：

  ```json
  "StartDefaultPageName": "Accelerator-CommunityFix"
  ```

- 启动软件时默认开启加速：

  在 `ProxySettings.json` 中找到 `ProgramStartupRunProxy`，将其值改为 `true`，注意 `true` 不加引号：

  ```json
  "ProgramStartupRunProxy": true
  ```

保存两个文件后，重新启动 Steam++。不手动切换页面或点击加速按钮，检查软件是否自动进入“网页加速”页面，并自动开启加速。

**笔记**： 如果本地安装了 VMware，启动 Github 加速时会出现端口 443 被占用的异常。解决：运行`services.msc`，将服务`VMware Workstation Server`停止，并改为手动启动。

### Github 访问加速

有时候 Github 访问不了，可以下载并运行 [链接](https://gitee.com/OpenHUTB/sw/releases/tag/up) 中对应平台的软件（比如 Windows 平台中下载 [fastgithub-win-x64.zip](https://gitee.com/OpenHUTB/software/releases/download/speed_up_github/fastgithub-win-x64.zip) 解压后运行`FastGithub.UI.exe`即可正常访问Github）。


其他方法：[链接](https://www.cnblogs.com/ting1/p/18356265) 。

#### Ubuntu 下的配置

Linux 科学上网配置[教程](https://clash-verge-rev.github.io/guide/quickstart.html) 。下载[clash](https://github.com/zhongfly/Clash-premium-backup/releases/download/2023-09-05-gdcc8d87/clash-linux-amd64-n2023-09-05-gdcc8d87.gz) 。

首次启动`clash`，会新建文件`~/.config/clash/config.yaml`：
```shell
cd $HOME/.config/clash/
```
![ImageDepth](../img/internet/agent_config.jpg)
将Clash中的订阅地址写入`config.yaml`文件。

打开 Ubuntu 的“设置”管理，在“网络”内将“网络代理”的“自动”改为“手动”，根据以下内容进行填写 HTTP、HTTPS 和 Socks 地址
```shell
# HTTP 代理
127.0.0.1:7890

# HTTPS 代理
127.0.0.1:7890

# Socks 主机
127.0.0.1:7891
```

* stellar
先从[链接2](https://stellar.dog/signup?c=vyhcgy)中注册并下载Ubuntu的客户端
```shell
# 安装客户单
sudo dpkg -i stellar_10.2.2_amd64.deb
# 登录账号后启动代理
```
![](../img/internet/stellar.png)

如果不能正常代理上网，尝试使用全局模式。

#### TortoiseGit 网络代理配置
如果使用TortoiseGit作为git的图形化界面软件，首页在文件资源管理器空白位置右键，选择`TortoiseGit->Setting`，然后在弹出的界面进行如下配置：
![ImageDepth](../img/internet/internet.jpg)