# 河洛文化科普与文章展示网站

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/51565) · [GitHub](https://github.com/ouyangxiaobai/heluo-culture-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/heluo-culture-ssm)

编辑人员维护文化栏目和图文内容，访客按分类浏览并留言。SorttypeController 处理栏目，ArticleController 管理文章，LiuyanController 对应访客反馈。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 文化首页

![文化首页](docs/1.png)

### 图文列表

![图文列表](docs/2.png)

### 文章详情

![文章详情](docs/3.png)

### 后台内容管理

![后台内容管理](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 10 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE kpxc CHARACTER SET utf8mb4;
USE kpxc;
SOURCE schema.sql;
~~~

## 部署应用

配置 [jdbc.properties](src/main/resources/jdbc.properties)。使用 JDK 8 和 Maven 3，在 pom.xml 所在目录运行 `mvn clean package`，将 target 下的 WAR 部署至 Tomcat 8.5，按实际上下文路径访问。 默认 WAR 名为 CommonWeb，入口为 [index.jsp](src/main/webapp/index.jsp)。

请勿将本机数据库口令提交到仓库。

## 功能检查

新建一个文化栏目，发布一篇自有图文，核对列表摘要和正文。提交一条测试留言，检查管理端能否查看。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
