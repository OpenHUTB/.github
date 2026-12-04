title: 主页

# [OpenHUTB 社区](https://github.com/OpenHUTB)

欢迎使用开源孪创（Open source Humanoid-vehicle Twin Build, OpenHUTB），该社区提供一款加速**人**和**载具**代理开发的影视级模拟器，其中人包括人形机器人（Humanoid）和仿生人（Android），载具包括[地面载具](https://openhutb.github.io/doc/vehicle/)、[空域载具](https://openhutb.github.io/air_doc/)、[水域载具](https://openhutb.github.io/mujoco_plugin/underwater/)，社区本身采用[分布式架构](./community/architecture.md)。

- [1.简介](#list)
- [2.开发配置](#dev)
- [3.问题](#questions)
- [4.社区](#propaganda)

OpenHUTB 倡导开源协作精神，提供完备的学习资源。参与者可以参与文档优化与程序修缮，在实践中锻炼实操技能、提升动手能力，认识更多志同道合的伙伴，在开源协作的过程中提升自己。


## 1. 简介** <span id="list"></span>

- [OpenHUTB 模拟器简介](./simulator.md)

- 第一次参与开源项目请参考 **[贡献指南](https://openhutb.github.io/.github/CONTRIBUTING/)** 、非代码开发人员请参考[基于浏览器的贡献指南](./contribute/codespace.md)，提交前先看 [贡献小贴士](https://github.com/OpenHUTB/.github/blob/master/contribute-tips.md)：拆成小改动、一个 PR 只改一个主题、别夹带无关文件。



- [git 教程](https://openhutb.github.io/git/?locale=zh_CN)、[Markdown 教程](https://docs.github.com/zh/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)、[Python 教程（到第 13 章）](https://liaoxuefeng.com/books/python/introduction/index.html)、[C++ 教程](https://www.runoob.com/cplusplus/cpp-tutorial.html)

- 记住，自始至终，你可以利用 [Markdown](https://docs.github.com/zh/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) 撰写文档，减少沟通的认知障碍。

- [使用工具列表](./tools/tools.md)。

- 需要制作项目演示或功能讲解视频，参考 [视频制作流程](./contribute/video_editing.md)：从写脚本、录屏、剪接到导出成片的通用步骤。

- 撰写论文请参考[互联网上的论文写作技巧](./paper/paper_tips.md)


## 2. 开发配置 <span id='dev'></span>

- [搭建自定义开发环境](env/env_conf.md)

- [合并提交](contribute/dev/merge_commit.md)

- [免费开源远程办公解决方案：rustdesk+tailscale](remote/rustdesk_tailscale.md)

- [给 Ubuntu 虚拟机硬盘扩容](./contribute/dev/vm_disk.md)

- [在 VS Code 中提交和推送修改](./contribute/dev/vscode_push.md)

- [使用 TortoiseGit 解决合并冲突](./contribute/resolve_conflict.md)

- [PyCharm 使用教程](./contribute/pycharm-tutorial.md)


## 3. 问题 <span id="questions"></span>

- 如果参与过程中遇到任何问题，请参考 [提问技巧](./community/ask_question.md) 和 [注意事项](contribute/note.md) 或在对应项目的 [Issues页面](https://github.com/OpenHUTB/hutb/issues) 提出问题。

- 如要加入组织、添加项目、获得更高权限等需要请把github用户名发送到邮箱 [open@hutb.edu.cn](mailto:open@hutb.edu.cn) 。

- 网络不稳定的时候可以参考 [github 加速方案](./tools/internet.md)。


## 4. 社区  <span id="propaganda"></span>

- [用户的社区参与度月度统计情况](https://github.com/OpenHUTB/.github/actions) - 在 Actions 的 User Activity Report 工作流中，每月 1 日 00:00（UTC）自动统计上月数据；结果以 Artifacts 形式附在该次运行记录中，需要时下载 data.csv，过期后需手动重跑。

- [社区每个仓库的月度变化统计情况](https://github.com/OpenHUTB/.github/tree/master/reports)

- [Markdown 一键发到各个社交平台](./tools/markdown2anything.md)


OpenHUTB 的其他非主要平台包括：
- [gitee](https://gitee.com/OpenHUTB)
- [gitcode](https://gitcode.com/OpenHUTB)
- [gitlink](https://gitlink.org.cn/OpenHUTB)
- [红山开源](https://osredm.com/OpenHUTB)
- [阿里云](https://codeup.aliyun.com/6a64b5ff637ebe3073ca8044/OpenHUTB)
- [atomgit](https://atomgit.com/OpenHUTB)
- [腾讯工蜂](https://git.code.tencent.com/OpenHUTB)

社交平台包括：

|  |  |  |  |
|:---:|:---:|:---:|:---:|
| ![](./img/social/webchat.png) | ![](./img/social/TwinBuild.jpg) | ![](./img/social/zhihu.jpg) |![](./img/social/bilibili.jpg) |
| [微信公众号](https://mp.weixin.qq.com/mp/profile_ext?action=home&__biz=MzI2ODk5MzE5Ng==) | 微信 | [知乎](https://www.zhihu.com/people/OpenHUTB)  | [B 站](https://space.bilibili.com/479231494) |
| ![](./img/social/xiaohongshu.jpg) | ![](./img/social/Twitter.png) | ![](./img/social/Youtube.png) | ![](./img/social/sponsor.png) |
| [小红书](https://www.xiaohongshu.com/user/profile/62977010000000002102bc47) | [Twitter(X)](https://x.com/OpenHUTB) | [Youtube](https://www.youtube.com/@OpenHUTB)  | [赞助](https://ko-fi.com/openhutb) |

**备注：**

开源亨创社区不搭建自己独立的平台，主要有以下几个原因：

- **避免信息孤岛**：防止独立平台生成“信息孤岛”而造成社区分裂。
- **降低维护成本**：独立平台的维护成本较高。
- **践行去中心化理念**：降低用户参与门槛。
- **规避风险与保障可持续性**：避免因依附平台的限制而影响社区发展。

通过以上方式，使社区能够更加专注于核心使命。

- 参与过程中如果遇到问题，建议按以下步骤解决：
  1. 先阅读 [提问技巧](./community/ask_question.md)，学习如何高效描述问题。
  2. 了解 [注意事项](./contribute/note.md)，避免常见误区。
  3. 如果问题仍未解决，请前往对应项目的 [Issues 页面](https://github.com/OpenHUTB/hutb/issues) 提交新问题。

