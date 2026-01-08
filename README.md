# MVCX

A lightweight and fast web application scaffold built on Vert.x, MyBatis, Guice, and Freemarker. Requires JDK 8 or above.

[中文文档](#中文文档)

## Features

- **Guice-based IoC Container**: Bean management through Guice. Configure package paths (`action.package`, `biz.package`, etc.) in `config.json` to control the scope of managed beans.
- **Vert.x HTTP Framework**: Requests and business logic are decoupled through an event mechanism. Business logic modules support multi-instance deployment for improved throughput.
- **Cookie-based Session Sharing**: Supports distributed deployment by default without requiring a separate shared session storage.
- **Role-based Access Control**: Integrated permission control module based on roles and users (page access level, not data permissions).

## Project Structure

```
core/                       # Core framework module
demo/                       # Demo application
 ├── app/
 │   ├── assets/            # Static resources
 │   │   ├── js/
 │   │   ├── css/
 │   │   └── img/
 │   ├── temples/           # Freemarker templates
 │   │   └── index.ftl
 │   └── deploy/
 │       ├── build.sh       # Deployment script
 │       └── sql/           # Database initialization scripts
 └── src/
     ├── main/
     │   ├── guda.mvcx.demo.action/   # Web request handlers
     │   ├── guda.mvcx.demo.biz/      # Business logic
     │   └── guda.mvcx.demo.dao/      # Data access layer
     └── resources/
         ├── auth.properties          # Page permission configuration
         ├── mapper/                   # MyBatis mapper files
         │   └── userDAO.xml
         └── config.json              # Global configuration
```

## Quick Start

### Example Action

Actions are defined using `@Action` (on class) and `@Req` (on method) annotations to configure routing. Action methods support `RoutingContext`, `PageQuery` (pagination), and `Form` (form submission) parameters by default.

```java
@Action
@Singleton
@Req("blog")
public class BlogAction {

    @Inject
    private UserBiz userBiz;
    @Inject
    private BlogBiz blogBiz;

    @Req(value = "list")
    public String list(RoutingContext context, BlogQuery blogQuery) {
        blogQuery.setUserId(AuthUser.getCurrentUser().getUserId());
        blogQuery.setPageSize(10);
        BizResult bizResult = userBiz.queryBlogForAdmin(blogQuery);
        context.data().putAll(bizResult.data);
        return "blog/list.ftl";
    }

    @Req(value = "edit")
    public String edit(BlogEditForm blogEditForm, @ReqParam("blogId") Long blogId) {
        if (blogId == null) {
            return "error.ftl";
        }
        BizResult detail = blogBiz.queryForEdit(blogId);
        blogEditForm.initForm((BlogDO) detail.data.get("blogDO"));
        return "blog/edit.ftl";
    }

    @Req(value = "create")
    public String create() {
        return "blog/create.ftl";
    }

    @Req(value = "create", method = HttpMethod.POST)
    public String doCreate(BlogForm blogForm) {
        if (blogForm.validateError()) {
            return "blog/create.ftl";
        }
        BlogDO blogDO = blogForm.toDO();
        blogDO.setUserId(AuthUser.getCurrentUser().getUserId());
        blogDO.setBlogStatus(BlogStatusEnum.init.getVal());
        blogDO.setCountView(0);
        blogDO.setTagBest(0);
        blogDO.setTagTop(0);
        BizResult bizResult = blogBiz.create(blogDO);
        if (bizResult.success) {
            return "blog/saveSuccess.ftl";
        }
        return "error.ftl";
    }

    @Req(value = "update", method = HttpMethod.POST)
    public String update(BlogEditForm blogEditForm) {
        if (blogEditForm.validateError()) {
            return "blog/edit.ftl";
        }
        BlogDO blogDO = blogEditForm.toDO();
        BizResult bizResult = blogBiz.update(blogDO);
        if (bizResult.success) {
            return "blog/saveSuccess.ftl";
        }
        return "error.ftl";
    }
}
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

# 中文文档

一个基于 Vert.x、MyBatis、Guice 和 Freemarker 构建的轻量级快速 Web 应用脚手架。需要 JDK 8 及以上版本。

## 框架特点

- **基于 Guice 的 IoC 容器**：通过 Guice 管理 Bean。在 `config.json` 中配置 `action.package`、`biz.package` 等包路径来控制容器管理 Bean 的范围。
- **基于 Vert.x 的 HTTP 框架**：请求与业务逻辑通过 event 机制解耦，业务逻辑模块支持多实例部署，提高业务处理容量。
- **基于 Cookie 的 Session 共享机制**：默认支持分布式部署，不需要单独提供共享的 Session 存储。
- **基于角色的权限控制**：集成了基于角色、用户的权限控制模块（页面访问级别，不涉及数据权限）。

## 工程结构说明

```
core/                       # 核心框架模块
demo/                       # 演示工程代码
 ├── app/
 │   ├── assets/            # 静态资源文件
 │   │   ├── js/
 │   │   ├── css/
 │   │   └── img/
 │   ├── temples/           # Freemarker 模板文件
 │   │   └── index.ftl
 │   └── deploy/
 │       ├── build.sh       # 部署启动脚本
 │       └── sql/           # 数据库初始化脚本
 └── src/
     ├── main/
     │   ├── guda.mvcx.demo.action/   # 负责 Web 请求 Action
     │   ├── guda.mvcx.demo.biz/      # 负责业务逻辑处理
     │   └── guda.mvcx.demo.dao/      # 负责数据库访问
     └── resources/
         ├── auth.properties          # 页面权限配置文件
         ├── mapper/                   # MyBatis 配置文件
         │   └── userDAO.xml
         └── config.json              # 全局配置文件
```

## 快速开始

### Action 示例

通过 `@Action`（注解在类上）和 `@Req`（注解在方法上）注解来标记请求的路由。Action 方法默认支持 `RoutingContext`、`PageQuery`（分页）和 `Form`（表单提交）参数。

```java
@Action
@Singleton
@Req("blog")
public class BlogAction {

    @Inject
    private UserBiz userBiz;
    @Inject
    private BlogBiz blogBiz;

    @Req(value = "list")
    public String list(RoutingContext context, BlogQuery blogQuery) {
        blogQuery.setUserId(AuthUser.getCurrentUser().getUserId());
        blogQuery.setPageSize(10);
        BizResult bizResult = userBiz.queryBlogForAdmin(blogQuery);
        context.data().putAll(bizResult.data);
        return "blog/list.ftl";
    }

    @Req(value = "edit")
    public String edit(BlogEditForm blogEditForm, @ReqParam("blogId") Long blogId) {
        if (blogId == null) {
            return "error.ftl";
        }
        BizResult detail = blogBiz.queryForEdit(blogId);
        blogEditForm.initForm((BlogDO) detail.data.get("blogDO"));
        return "blog/edit.ftl";
    }

    @Req(value = "create")
    public String create() {
        return "blog/create.ftl";
    }

    @Req(value = "create", method = HttpMethod.POST)
    public String doCreate(BlogForm blogForm) {
        if (blogForm.validateError()) {
            return "blog/create.ftl";
        }
        BlogDO blogDO = blogForm.toDO();
        blogDO.setUserId(AuthUser.getCurrentUser().getUserId());
        blogDO.setBlogStatus(BlogStatusEnum.init.getVal());
        blogDO.setCountView(0);
        blogDO.setTagBest(0);
        blogDO.setTagTop(0);
        BizResult bizResult = blogBiz.create(blogDO);
        if (bizResult.success) {
            return "blog/saveSuccess.ftl";
        }
        return "error.ftl";
    }

    @Req(value = "update", method = HttpMethod.POST)
    public String update(BlogEditForm blogEditForm) {
        if (blogEditForm.validateError()) {
            return "blog/edit.ftl";
        }
        BlogDO blogDO = blogEditForm.toDO();
        BizResult bizResult = blogBiz.update(blogDO);
        if (bizResult.success) {
            return "blog/saveSuccess.ftl";
        }
        return "error.ftl";
    }
}
```

## 开源协议

本项目基于 MIT 协议开源 - 详见 [LICENSE](LICENSE) 文件。
