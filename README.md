# pet-adopt-system
宠物领养系统
一个基于 Java Web 的宠物领养管理系统，支持管理员对宠物信息、领养申请、用户等进行统一管理，同时为用户提供宠物浏览与在线领养申请功能。
主要功能
管理员端
📋 宠物管理：添加、编辑、删除、查询宠物信息（品种、年龄、性别、健康状态、照片等）
📝 领养申请审核：查看用户提交的领养申请，审批通过或拒绝
👥 用户管理：管理注册用户信息
📊 数据统计：查看领养情况、宠物数量等概览信息

用户端
🏠 浏览宠物：查看可领养的宠物列表及详情
❤️ 提交领养申请：选择心仪宠物并提交领养申请
📄 查看申请进度：跟踪自己的领养申请状态（待审核 / 已通过 / 已拒绝）

技术栈
后端
Java、Servlet / JSP

数据库
MySQL

前端
HTML、CSS、JavaScript、JSP

服务器
Tomcat

工具
Maven（如适用）、JDBC

项目结构
pet-adopt-system/
├── src/
│   └── main/
│       ├── java/          # Java 源代码（Servlet、DAO、Entity 等）
│       ├── resources/     # 配置文件（数据库连接等）
│       └── webapp/        # 前端页面（JSP、HTML、CSS、JS）
│           ├── admin/     # 管理员页面
│           ├── user/      # 用户页面
│           └── WEB-INF/   # 配置与受保护资源
├── pom.xml                # Maven 依赖配置（如使用 Maven）
└── README.md

访问系统
首页
http://localhost:8080/pet-adopt-system/
管理员登录
http://localhost:8080/pet-adopt-system/admin/login.jsp
用户登录
http://localhost:8080/pet-adopt-system/user/login.jsp

默认账号
管理员
admin
admin123
测试用户
user1
123456

开发说明
编码规范：UTF-8
数据库字符集：utf8mb4
所有页面需在 Tomcat 环境下运行，不支持直接浏览器打开

本项目仅供学习与交流使用。
如有问题或建议，欢迎提 Issue 或联系作者。
