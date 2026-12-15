# 基于SpringBoot+Vue的校园二手图书交易平台设计与实现

**项目编号** `A-150`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-150，基于SpringBoot+Vue的校园二手图书交易平台设计与实现」。具体材料以回复为准。

## 项目简介

基于 Java+MySQL 的校园二手图书交易平台，采用前后端分离架构（Spring Boot + Vue3 + Element Plus），实现校园内二手图书的发布、检索、交易、管理等完整业务流程。

为管理员提供订单、图书、认证、用户、菜单、角色等后台管理能力，保证基础数据可维护、业务记录可追溯。

后端由 AuthController、VerificationController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员（admin）**　系统管理，用户审核，图书审核，数据统计。
- **普通用户（user）**　图书发布、购买、订单管理、评价。

#### 核心功能

**用户认证模块**

- **用户注册**　用户名、密码、确认密码、手机号、邮箱。
- **个人信息管理**　修改个人资料、修改密码、上传头像（头像同步显示在右上角）。

**图书管理模块**

- **图书分类管理（管理员）**　分类的增删改查。
- **用户发布图书**　书名、作者、ISBN、分类、品相（全新/九成新/八成新/七成新及以下）、原价、售价、图片上传、描述。
- 图书列表（支持按书名、作者、分类、品相筛选，分页展示）。

**订单管理模块**

- **下单购买**　用户选择图书下单。
- **订单状态流转**　待付款 → 待发货 → 待收货 → 已完成 / 已取消。
- **订单列表**　按状态筛选，分页展示。
- **订单详情**　查看订单完整信息。

**评价管理模块**

- **交易评价**　交易完成后买家对图书和卖家评分评价。
- **评价列表**　查看评价记录，分页展示。
- **评价管理（管理员）**　查看/删除违规评价。

**用户管理模块（管理员）**

- **用户列表**　查看所有用户，分页展示。
- **用户状态管理**　启用/禁用用户。

**系统管理模块（管理员）**

- **菜单管理**　菜单的增删改查（隐藏菜单管理选项本身）。
- **角色菜单分配**　为角色分配菜单权限（隐藏菜单管理选项）。
- **动态菜单**　根据用户角色动态获取菜单。

**数据统计模块（管理员首页）**

- **用户增长趋势图（折线图）**　近12个月用户注册趋势。
- **图书分类分布图（饼图）**　各分类图书数量占比。
- **交易趋势图（折线图）**　近12个月交易量趋势。
- **图书品相分布图（柱状图）**　各品相图书数量。
- **热门图书TOP10（横向柱状图）**　销量最高的10本图书。
- **订单状态分布图（饼图）**　各状态订单占比。
- **数据概览卡片**　总用户数、总图书数、总订单数、总交易额。

图片上传组件（图书封面、用户头像）。

- **展示列**　订单编号 / 图书ID / 买家ID / 卖家ID / 交易价格 / 订单状态：0待付款 1待发货 2待收货 3已完成 4已取消 5退款中 6已退款 / 收货地址 / 备注。

- **展示列**　用户ID / 真实姓名 / 学号 / 手机号 / 校园邮箱 / 认证状态：0待审核 1已通过 2已拒绝 / 拒绝原因 / 提交时间。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **索引**　主键与常用查询字段（如 sys_menu、sys_role、sys_role_menu）建立索引，11 张表带显式索引定义。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/02.jpg)

[![订单状态流转图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-150/10.jpg)

图片来自项目原始截图、演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-150」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
