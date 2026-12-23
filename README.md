<div align="center">

# 🧋 shop · 奶茶饮品商城系统

**基于 SSM（Spring + SpringMVC + MyBatis + JSP）的奶茶商城 · 课程设计 / 学习项目**

<img src="https://img.shields.io/badge/Java-8-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="java" />
<img src="https://img.shields.io/badge/Spring-4.3.13-6DB33F?style=for-the-badge&logo=spring&logoColor=white" alt="spring" />
<img src="https://img.shields.io/badge/MyBatis-3.4.5-C71A36?style=for-the-badge" alt="mybatis" />
<img src="https://img.shields.io/badge/JSP-JSTL-FF5E1A?style=for-the-badge" alt="jsp" />
<img src="https://img.shields.io/badge/MySQL-5.7-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="mysql" />
<img src="https://img.shields.io/badge/Tomcat-9-F8D847?style=for-the-badge&logo=apachetomcat&logoColor=141321" alt="tomcat" />

</div>

## 📖 项目简介

一个 **SSM 架构的奶茶 / 饮品商城**（原页面标题为「奶茶店管理系统」）：顾客在前台浏览奶茶、加购、下单、支付、查看订单；管理员在后台维护商品、分类、推荐位、订单和用户。项目没有使用 Maven，依赖 jar 直接放在 `web/WEB-INF/lib` 中，是典型的 IDEA 传统 Java Web 工程结构。

## ✨ 功能模块

### 前台商城（index）

- 🏠 首页：轮播图、大图推荐位、小图推荐位、分类导航
- 🧋 商品列表（按分类 / 推荐位）、商品搜索、商品详情
- 🛒 购物车：加入购物车、修改数量、删除
- 📦 提交订单、支付（模拟支付）、支付成功页、我的订单
- 👤 用户注册、登录、注销、个人中心（修改收货信息 / 密码）

### 后台管理（admin）

- 🔑 管理员登录 / 注销、`AdminInterceptor` 登录拦截
- 🧋 商品管理：列表、新增、编辑、删除、上传封面
- 🗂 分类管理：列表、新增、编辑、删除
- 🖼 首页推荐位维护（轮播图 / 大图 / 小图：`topSave`、`topDelete`）
- 🧾 订单管理：订单列表、处理订单、完成订单、删除订单
- 👥 用户管理：列表、新增、编辑、删除、重置密码
- 🔒 管理员修改密码

## 🧱 技术栈

| 分类 | 技术 |
| :--- | :--- |
| 后端框架 | Spring 4.3.13、Spring MVC、MyBatis 3.4.5 + mybatis-spring 1.3.1 |
| 视图层 | JSP、JSTL、jQuery、Bootstrap、Layer |
| 数据库 | MySQL 5.7（`mysql-connector-java 5.1.47`） |
| 其他 | 文件上传（`UploadUtil`）、XSS 过滤（`SafeUtil`）、分页（`PageUtil`）、Log4j |
| 运行环境 | JDK 8、Tomcat 8.5 / 9、IDEA Java Web 项目（无 Maven） |

## 📁 目录结构

```text
shop-ssm/
├── SSM.sql                     # 数据库脚本（脚本内建库名：shop2）
├── lib/                        # 额外的 Java EE jar
├── src/
│   ├── com/controller/         # IndexController（前台）、UserController、AdminController、AdminInterceptor
│   ├── com/service/            # AdminService、GoodService、OrderService、TopService、TypeService、UserService
│   ├── com/dao/                # 6 个 DAO 接口
│   ├── com/entity/             # Admins、Goods、Tops、Types、Orders、Items、Users
│   ├── com/util/               # PageUtil、SafeUtil、UploadUtil
│   ├── mapper/*.xml            # MyBatis 映射文件
│   ├── spring-mvc.xml / spring-mybatis.xml / mybatis-config.xml
│   └── jdbc.properties / log4j.properties
└── web/
    ├── index.jsp               # 入口，自动跳转到 index/index
    ├── admin.jsp               # 后台入口，跳转到 admin/login.jsp
    ├── index/*.jsp             # 前台页面
    ├── admin/*.jsp             # 后台页面
    ├── picture/ ...            # 商品图片等静态资源
    └── WEB-INF/
        ├── web.xml
        └── lib/                # 22 个依赖 jar（Spring、MyBatis、MySQL 驱动、JSTL 等）
```

## 🚀 快速开始

### 1. 准备环境

- JDK 8
- Tomcat 8.5 / 9.x
- MySQL 5.7（或 MySQL 8，需将 `mysql-connector-java` 替换为 8.x 驱动并修改驱动类）
- IDEA Ultimate（推荐，方便配置 Web facet）

### 2. 导入数据库（注意库名）

`SSM.sql` 内部写的是 `CREATE DATABASE shop2` / `USE shop2`，而 `src/jdbc.properties` 连接的是 `shop` 库，两者不一致，**二选一处理**：

- 方式 A（推荐）：导入后修改 `src/jdbc.properties` 的库名为 `shop2`；
- 方式 B：把 `SSM.sql` 里的库名改成 `shop` 再导入，或导入后执行 `CREATE DATABASE shop;` 再将表复制到 `shop`。

```properties
# src/jdbc.properties
jdbc.url=jdbc:mysql://localhost:3306/shop2?useUnicode=true&characterEncoding=utf-8&useSSL=false&serverTimezone=Asia/Shanghai&autoReconnect=true&failOverReadOnly=false
jdbc.username=root
jdbc.password=root
```

### 3. 启动项目

1. 用 IDEA 打开本目录（或新建 Java Web 项目并指向本目录）。
2. 在 `Project Structure → Modules → Web` 中：Web Resource Directory 指向 `web`，部署描述符指向 `web/WEB-INF/web.xml`。
3. 将 `web/WEB-INF/lib` 加入模块依赖（原工程还引用 Java EE 6 库，Tomcat 自带的 Servlet/JSP API 即可）。
4. 添加 Tomcat 9 运行配置，Artifact 选择 `Web Application: Exploded`，Application context 设为 `/shop`。
5. 启动后访问：

| 入口 | 地址 |
| :--- | :--- |
| 前台首页 | http://localhost:8080/shop/ （自动跳转到 `/shop/index/index`） |
| 后台登录 | http://localhost:8080/shop/admin/login.jsp |

### 4. 测试账号

| 角色 | 账号 | 密码 |
| :--- | :--- | :--- |
| 后台管理员 | `admin` | `123456` |
| 前台用户 | `user1` / `user` | `123456` |

## ⚠️ 注意事项 / 已知问题

- 这是一个 **2023 年的课程练习项目**（Spring 4 + JSP），技术较老，适合学习 SSM 传统 Web 开发流程，不建议直接作为毕业设计提交。
- **库名不一致**：`SSM.sql` 建的是 `shop2`，配置文件连的是 `shop`，务必按上面说明调整，否则启动会报找不到数据库 / 表。
- `web/WEB-INF/lib` 中包含 `servlet-api.jar`，部署到 Tomcat 时如果出现 `servlet-api` 冲突警告，可在 Artifact 中排除该 jar 或移除。
- 前端图片资源在 `web/picture/`、`web/index/images/`、`web/admin/img/`，如页面图裂请检查这些目录是否完整。
- 支付（`pay.jsp` / `payok.jsp`）为模拟流程，未接入真实支付。
- 仓库已剔除 `out/` 编译产物和 `.idea/` 配置，保留 `web/WEB-INF/lib` 依赖 jar。

## 📜 声明

- 本项目为个人在校期间的课程练习整理存档，**仅供学习交流**，请勿用于商业用途。
- 项目中的页面模板与静态资源来自公开教程，版权归原作者所有；如有侵权请联系删除。

## ☕ 支持一下

<p align="center">
  <i>代码不易，如果这个项目帮到了你，欢迎请我喝杯咖啡、给我加个油 ⚡</i>
</p>

<p align="center">
  <img src="./assets/reward-code.png" width="190" alt="微信赞赏码" />
</p>

<p align="center">
  <sub>📱 微信扫一扫 · 金额随意 · 感谢每一份支持 💛</sub>
</p>

---

<div align="center"><sub>整理自早期课程练习 · 仓库维护：<a href="https://github.com/zcs44944">zcs44944</a></sub></div>
