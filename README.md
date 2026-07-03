# 智慧商品信息管理系统 (Smart Shop)

**一站式商品信息管理平台** — 静态演示版本

## 📋 项目简介

这是一个基于 Spring Boot 3.2 + Thymeleaf + MyBatis + Spring Security + Redis 的全栈商品信息管理系统。本仓库为前端页面的静态演示版本。

## ✨ 功能特性

- 📦 **商品管理** — 商品的新增、编辑、删除，多维度信息维护
- 🔍 **智能搜索** — 按分类、名称、价格区间灵活组合查询
- 📄 **分页浏览** — 海量数据分页展示
- 🛡️ **权限管控** — 管理员与普通用户分级授权
- ⚡ **缓存加速** — Redis 双重缓存支持
- 📊 **分类管理** — 商品分类清晰归类

## 🛠 技术栈

| 技术 | 说明 |
|------|------|
| Spring Boot 3.2.0 | 后端框架 |
| Thymeleaf | 模板引擎 |
| MyBatis | ORM 框架 |
| MySQL | 数据库 |
| Spring Security | 安全认证 |
| Redis | 缓存 |
| PageHelper | 分页插件 |
| Maven | 项目构建 |

## 🌐 在线预览

访问 GitHub Pages: `https://<username>.github.io/onetap/`

## 🚀 本地运行（完整版）

```bash
# 1. 克隆后端项目
git clone <backend-repo-url>
cd smart-shop-sakura

# 2. 配置数据库和 Redis
# 创建 MySQL 数据库 sakura，执行 src/sql/sakura.sql
# 确保 Redis 服务运行在 localhost:6379

# 3. 启动项目
mvn spring-boot:run

# 4. 访问
# http://localhost:8080/login
```

## 📸 页面截图

- 登录页 / 首页框架 / 欢迎页
- 商品列表 / 添加商品 / 编辑商品
- 分类管理

## 📝 测试账号

| 角色 | 用户名 | 密码 |
|------|--------|------|
| 管理员 | admin | 123456 |
| 普通用户 | bob | 123456 |
