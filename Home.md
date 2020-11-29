# 软件质量管理文档初稿

前言...

## 0. 如何编辑本文档

Github 提供了Wiki文档的添加和编辑功能，并可查看历史编辑记录，比较历次修订以及还原更改，请在提交修改时著名修改信息。详细信息请参考[Github官方文档](https://docs.github.com/cn/free-pro-team@latest/github/building-a-strong-community/viewing-a-wikis-history-of-changes)

## 1. 代码规范

根据公司的主营业务范围，主要用到的编程语言依次为 Python, C++, Java, 分别对应数据分析和深度学习，嵌入式开发，以及安卓平台的部署。公司采用业界主流的 Google Style 对以上三种编程语言进行规范。

* Python: 请参考[中文版Python代码规范](https://www.runoob.com/w3cnote/google-python-styleguide.html)，或[英文原版 Google Style Guide](https://google.github.io/styleguide/pyguide.html)
* C++:    请参考[中文版C++代码规范](https://zh-google-styleguide.readthedocs.io/en/latest/google-cpp-styleguide/)，或[英文原版 Google Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml)
* Java:   请参考[中文版Java代码规范](https://www.jianshu.com/p/c0e5a4a896be)，或[英文原版 Google Style Guide](https://google.github.io/styleguide/javaguide.html)

## 2. 版本管理

软件项目主要遵循[GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)的版本管理原则。

## 3. 项目README文档编写

每个项目需要撰写Markdown类型的文档，并放在项目仓库的根目录中。文档必须包含**项目名称和说明，运行需求，安装说明**三项内容。文档的撰写应尽量细致，并根据功能的变化及卡法状态等即使更新文档信息。参考图像标注软件[labelme的文档](https://github.com/wkentaro/labelme)，所有建议撰写的条目为：

### 名称和说明 Name and description

说明项目的名称以及对项目的简短介绍

### 徽章 Badges

可以在项目名称下面添加一些表达元数据的小图像，例如所有测试是否通过，软件当前维护的版本等。可以使用 [Shileds](http://shields.io/) 把一些 badges 添加到 README，许多服务也有添加 badge 的说明。

### 视觉效果 Visuals

根据实际项目本身的情况，添加屏幕截图，动图，或者视频，用以对效果的进一步展示说明。

### 运行需求 Requirements

说明项目运行所需要的系统配置，环境变量，第三方依赖库等条件。

### 安装 Installation

介绍不同操作系统或虚拟环境下的软件安装方式，列出具体安装步骤有助于消除不确定性，并让人们尽可能快地运行该项目。

### 用法 Usage

自由使用示例，并显示预期的输出。

### 支持 Support

告诉用户可以去寻求帮助的地方，可能是一个 issue tracker、聊天室、电子邮件地址等或任意组合。

### 开发 Development

针对项目开发者或维护者的专门文档。

### 致谢 acknowledgment

向对项目做出贡献的人表示感谢。

### 证书 License

允许其他人如何使用你的项目。

### 项目日志

记录项目的开发过程。