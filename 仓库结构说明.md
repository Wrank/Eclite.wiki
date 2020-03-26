# Eclite 仓库结构说明


## 总览

Eclite根据代码的相关性来划分仓库。结构如下

* Eclite
    * EcliteDocs
    * EcliteCore
    * Eclite
    * EcliteUtils
    * EcliteAdminConsole
    * EclitePages

### [Eclite](https://github.com/Wrank/Eclite)

整合的仓库，也是项目启动时的运行目录，它是其他所有仓库的父仓库，当克隆代码时，记得在此目录下运行
```
git submodule init
```
以获取完整的代码

### [EcliteDocs](https://github.com/Wrank/EcliteDocs)

保存项目详细文档的仓库，使用Sphinx渲染，并最终部署到Read the Docs上。

### [EcliteCore](https://github.com/Wrank/EcliteCore)

保存项目核心组件的仓库，包括路由，用户认证，支付等核心功能。

### [EcliteUtils](https://github.com/Wrank/EcliteUtils)

项目中使用到的一些工具代码，包括自动化部署脚本，Swagger API生成代码，一键启动应用脚本等。

### [EcliteAdminConsole](https://github.com/Wrank/EcliteAdminConsole)

Eclite的后台管理控制台，包括数据的增删查改，统计以及日志分析功能。

### [EclitePages](https://github.com/Wrank/EclitePages)

Eclite的前端界面，包括商家端和消费者端，消费者端主要提供商品的浏览，购买等操作；商家端主要提供商品信息的管理以及销售情况的统计。