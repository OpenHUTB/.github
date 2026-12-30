# Markdown 一键发到微信/知乎/小红书/Twitter

## 运营者权限申请

已有运营者权限跳过该步骤。将以下邮件模板填好并<a href="mailto:open@hutb.edu.cn">发送到邮箱 open@hutb.edu.cn</a>，邮件主题：`申请运营者权限`
```text
GitHub 用户名：XXX
邮箱：xxx@xx.com
微信号：xxx（需要提前关注“开源孪创”公众号才可以绑定运营者）
申请原因：在“开源孪创”微信公众号发表《公众号文章名称》

（选填）
姓名：
单位：
联系方式：
选题、草稿等
```

## 内容制作

包括但不仅限于与开源孪创所用技术和工具的开源新闻、开源项目介绍、[已有文档](https://openhutb.github.io/doc/)整理、已有项目整理（[ROS示例](https://openhutb.github.io/ros2/)、[毕业论文](https://github.com/OpenHUTB/sim)、[地面载具示例](https://openhutb.github.io/doc/used_by/) 、[空域载具示例](https://openhutb.github.io/air_doc/third/used_by/)、[具身人示例](https://openhutb.github.io/doc/pedestrian/humanoid/)、[神经网络示例](https://openhutb.github.io/nn/)）等。

其他内容包括：[视频编辑](./video.md)。

## VS Code 操作流程

* 安装 [VS Code](https://code.visualstudio.com/download)，并在右侧的`扩展`中安装 Markdown2Anything 插件

* 打开任意 .md 文件，右键 → Markdown2Anything: 预览

* 工具栏按钮选择目标操作，比如“微信经典”、“知乎精选”、“小红书风格”等。


## 微信公众号

<!-- 
* 点击上面工具栏中的“微信”->“上传到草稿箱”

* 从微信公众号的“设置与开发”->“账号设置”->“注册信息”中找到“AppID”

* 从微信公众号的“设置与开发”->“开发接口管理”->“微信开发者平台”->“我的业务与服务”->“公众号”->开发密钥->启用“AppSecret”
-->


为了便于手机端阅读，设置**统一的样式**：

风格选左上角下拉菜单的**微信经典**。

在预览页面点击“更多 -> 设置 -> 打开自定义样式面板”，拖到最下面的“CSS 编辑器”，输入以下内容（这里以调整标题的字体大小为例）：

```css
.article-wrapper h2 {
    font-size: 19px;
}
.article-wrapper h3 {
    font-size: 18px;
}
.article-wrapper h4 {
    font-size: 17px;
}
```
点击“应用”，即可在预览窗口看到改变后的字体大小。


需要检查的正文内容包括：

* 图片前后如果有多余的空行，则需要删除
* 图注是否正常显示或重复显示
* 如果公式、表格、伪代码、流程等在预览时出现不在一行的混乱情况，改用截图粘贴上去
* 出现超过 5MB 的 gif 动图一般会上传失败的现象，请使用 ScreenToGif “编辑-> 减少帧数”、“图像 -> 调整大小” 来压缩
* Python、配置文件等代码的 `class`、`def`、`return` 等关键字后面是否出现：缺少空格、代码未正确对齐的情况，同时保持原来**代码的缩进**
* 模拟器表述统一使用 OpenHUTB、Carla、AirSim（注意大小写）
* 一行中最前面的冒号`:`需要删除
* 文中尽量包含能够跳转到公众号内部的文章、视频等，应该用公众号内的链接，实现直接点击跳转到前面发表的内容
* 文档中的链接复制时不会出现在公众号文章中，需要贴出全部的链接
* 文章需要包括一定图像和动图，不能全部是文字；
* 必要的公式、核心代码、原理的说明；
* 文字、图片等内容不能有任何 AI 的风格和痕迹


需要检查的发表选项：

* 标题要尽可能吸引人
* 必填发表选项：**作者**（OpenHUTB 或 [github 用户名](../community/find_author.md) 或真实姓名）、封面（最具代表性和吸引力）、摘要、原创声明（必须勾选）、原文链接（一般为参考的文档在线地址）
* 选填发表选项：合集（选择放到最接近的合集中）
* 选填内容：在文章最后填写编辑和审核（如有）

确认检查完成后，选中除了第一行标题外的所有内容，复制到微信公众号的草稿的正文部分。


发表过程：

* 设置定时发表：设置为离编辑完成最近的有群发通知的一天发表，发表时间必须离当前时间超过 1 天，短于一天的定时发表必须将预览链接等效果<a href="mailto:open@hutb.edu.cn">发送到邮箱 open@hutb.edu.cn</a>进行**审核发表**，不直接发表，否则解除运营者权限。


### 其他

在调整公众号文章格式的过程中，有对原文章的修改，请及时提交PR并完成在线文档的修复。

一般周一到周五发表原创文章，周末两天发表两个之前发表文章所生成的贴图（这个在公众号发表后会提醒自动生成贴图），一般不需要多大的修改，注意不合适的图片（比如公式、效果不好的图删了），如果生成的贴图效果不好，就删除该贴图，不发表。考虑发表的顺序为从时间最久的地方开始选择。

!!! 注意
    如果觉得安装 VS Code 太麻烦，可以使用[在线排版工具](https://openhutb.github.io/md2/)。


## 同步发布视频


### [知乎](https://www.zhihu.com/people/OpenHUTB)

[视频内容](https://www.zhihu.com/upload-video)上传视频后，选择最具代表性的`封面`，填写`标题与介绍`，视频标记为`个人观点仅供参考`，选中`原创视频`，所述领域选`科学 工程`，定时发表，选视频号发表后一天的时间。

文字内容风格选“知乎精选”。

### [B 站](https://space.bilibili.com/479231494)

点击[上传页面](https://member.bilibili.com/platform/upload/video/frame)的`上传视频`，选择`封面`，填写`标题`和`简介`，创作声明选`内容为自制：未经作者许可，禁止转载`，分区选`人工智能`，标签填`机器人仿真、开源社区`等，定时发布选视频号后一天。


### [小红书](https://www.xiaohongshu.com/user/profile/62977010000000002102bc47)

在[创作服务平台](https://creator.xiaohongshu.com/new/home)点击`发布视频笔记`，选择视频上传后，`编辑封面`选择最具代表性的图片，填写`标题`和`正文描述`，加入合适的合集，选中`原创声明`，添加组件`湖南工商大学`、引用笔记（如有），选择视频号后一天的`定时发表`。




“写长文”->“导入链接”

风格选“小红书”风格。


### [抖音](https://creator.douyin.com/creator-micro/content/upload?enter_from=dou_web)

在[上传页面](https://creator.douyin.com/creator-micro/content/upload?enter_from=dou_web)上传视频，填写标题和描述，设置横封面和竖封面，自主声明为`无需添加自主声明`，添加位置标签为`湖南工商大学`，设置`关联热点`（比如搜索`无人机`），同时发布到`今日头条`，发布设置填视频号发表后一天。



### [Twitter](https://x.com/OpenHUTB)

在[首页](https://x.com/home)中点击`Post`，点击弹出框的最左边的`Add media`进行视频的上传，点击同行的`Schedule`，选择当天的晚上`22.:15`，点击`Schedule`进行预约发表。

文档风格选“Twitter风格”，预览后截图，发布到 X 平台。


### [Youtube](https://www.youtube.com/@OpenHUTB)

点击[首页](https://www.youtube.com/@OpenHUTB)右上角的`创建`，并上传视频，填写英文的标题和说明，选择缩略图，选择观众为`不，内容不是面向儿童的`，3次点击`继续`，选择`公开`，安排时间填视频号发表后一天，时区选`GTM+08:00 (香港)`，最后点击`预订`。




## 发表审核

完成后，将以下邮件模板填好并<a href="mailto:open@hutb.edu.cn">发送到邮箱 open@hutb.edu.cn</a>，邮件主题：`申请发表公众号文章`
```text
github 用户名：XXX
邮箱：xxx@xx.com
申请原因：在“开源孪创”微信公众号发表《公众号文章名称》
预览链接或长图：https://mp.weixin.qq.com/s/RLZHx11olWrYezoFQ4E9lw （需替换）

（选填）
姓名：
单位：
联系方式：
选题、草稿等
```



## 参考

* [Markdown2Anything](https://marketplace.visualstudio.com/items?itemName=marsggbo.markdown2anything)
