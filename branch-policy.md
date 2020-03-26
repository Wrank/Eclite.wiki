# 分支策略

## 综述

本项目采用简单的**主-工作(Master-Working)**分支策略。

主分支（master）不允许直接推送，所有需要对主分支中代码进行修改的操作均通过拉取请求（pull request）实现。

当需要对代码进行修改时，应从主分支迁出（checkout）一个分支，并在其中进行工作。工作分支的名称应采用以下格式：

```
用户名/工作类型-（相关工作项Id）
```

其中，用户名和工作类型是必选项，相关工作项为可选项，仅在存在相关工作项时填入，例如修复某个bug，关闭某个Issue。

## 分支命名细则

下面对分支名的两个部分分别进行解释：

### 用户名

开发者的名称，没有特殊要求，只要协作者能辨认具体是哪一位开发者即可；一般与git配置中的用户名保持一致。

### 工作类型

按照工作的目的，工作类型被分为以下几类：

* dev

当开发者需要开发新的功能和特性时，使用此工作类型。从dev分支合并到主分支的拉取请求（pull request）必须包含完整的功能点，且要能通过单元测试和集成测试。

* fix

当系统出现一些问题，需要修复时，采用此工作类型。合并fix分支拉取请求的要求与dev分支一致。

### 相关工作Id

如果与开发

## 示例

### 开发功能

```
# 确保你本地的主分支代码与远端同步
(master)$ git pull

# 切出新的分支，并开始开发
(master)$ git checkout frankwu/dev
# 如果与某个Issue相关，那么需要在分支名中标识IssueID：frankwu/dev-issue#18
(frankwu/dev)$ code .

# 开发中
...
...
# 开发完成

# 切换到主分支并再次同步远端
(frankwu/dev)$ git checkout master
(master)$ git pull

# 切换到工作分支并使用变基（rebase）检查冲突
(master)$ git checkout frankwu/dev
(frankwu/dev)$ git rebase master

# 如果有冲突，与协作者协商解决

# 解决完冲突之后，将本地开发分支推送到远端，并准备提交拉取请求
(frankwu/dev)$ git push
```

### 修复bug

假设我需要处理的bug的ID为18：

```
# 确保你本地的主分支代码与远端同步
(master)$ git pull

# 切出新的分支，并开始修复bug
(master)$ git checkout frankwu/fix-bug#18

(frankwu/fix-bug#18)$ code .

# 处理中
...
...
# 处理完成

# 切换到主分支并再次同步远端
(frankwu/fix-bug#18)$ git checkout master
(master)$ git pull

# 切换到工作分支并使用变基（rebase）检查冲突
(master)$ git checkout frankwu/fix-bug#18
(frankwu/fix-bug#18)$ git rebase master

# 如果有冲突，与协作者协商解决

# 解决完冲突之后，将本地开发分支推送到远端，并准备提交拉取请求
(frankwu/fix-bug#18)$ git push
```