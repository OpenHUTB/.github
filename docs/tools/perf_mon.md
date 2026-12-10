# 使用性能监视器收集硬件资源使用记录

在进行开发和使用计算机的过程中，有时会碰到机器卡死等问题，如何找出原因成为一个急需解决的问题。
Windows 自带了一款 Perfmon(Performance Monitor) 性能监控工具，提供了图表化的系统性能实时监视器、性能日志和警报管理。通过添加性能计数器(Performance Counter)可以实现对 CPU、内存、网络、磁盘、进程等多类对象的上百个指标的监控，以帮助我们找出瓶颈的原因和出现的时间。

## 启动

按 `Windows + R`后输入 `perfmon`，即可打开性能监视器。

![性能监视器](../img/tools/perfmon.png)

点击“性能监视器”，在右窗格中单击右键，然后点击“添加计数器”。

![添加计数器](../img/tools/add_monitor.png)


在“可用计数器”列表中，选择所需的性能指标计数器类别，以显示对应指标的监控图形，

![选择所需的性能指标](../img/tools/add_category.png)

例如：

* CPU：Processor -> % Processor Time -> _Total

* 内存：Memory -> Available MBytes 和 % Committed Bytes In Use

* 磁盘：PhysicalDisk -> % Disk Time -> Total 和 Avg. Disk Queue Length

* 网络：Network Interface -> Bytes Total/sec -> 选择你的网卡

然后点击“添加”-->“确认”。指定数据文件的保存位置（默认在 C:\PerfLogs\），然后完成设置。



## 开始和停止记录

在“数据收集器”->“用户定义”下，找到刚才查顾念的数据集（这里显示的是 package），右键单击它，选择 “开始”，系统就会开始后台记录性能数据。

![](../img/tools/start.png)

当想要结束记录时，回来右键单击它，选择 “停止”。

然后点击“报告->用于定义->package”中找到新增加的条目，即可看到直观的性能变化数据。

![](../img/tools/perfmon_result.png)





## 参考

* [Windows自带性能监控工具Perfmon使用介绍](https://www.cnblogs.com/zhangwangvip/p/13731421.html)
* [使用性能监视器，收集硬件使用记录、自定义CPU 内存 网卡等使用历史记录](https://www.cnblogs.com/zhg1016/p/19218279)

