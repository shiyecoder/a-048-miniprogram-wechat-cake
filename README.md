# 基于SpringBoot+uni-app+微信小程序的蛋糕店微信小程序的设计与开发

**项目编号** `A-048`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-048，基于SpringBoot+uni-app+微信小程序的蛋糕店微信小程序的设计与开发」。具体材料以回复为准。

## 项目简介

**项目名称**　基于uniapp+vue2的蛋糕店微信小程序的设计与开发。

为管理员提供商品、用户、订单、优惠券、收货地址、统计等后台管理能力，保证基础数据可维护、业务记录可追溯。

后端由 AdminAddressController、WxAddressController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员(admin)**　系统最高权限，管理所有功能模块。
- **小程序用户(user)**　微信小程序端用户，浏览商品、下单、评价等。

#### 核心功能

**系统管理**

- **菜单管理**　菜单的增删改查，树形结构展示，支持目录/菜单/按钮三种类型（在菜单管理和分配菜单中隐藏菜单管理选项）。
- **角色管理**　角色的增删改查，为角色分配菜单权限。
- **用户管理**　管理后台用户，分配角色。

今日订单数/销售额/新增用户数/待处理订单数（数字卡片）。

**商品管理**

- **商品分类管理**　分类的增删改查，分类图片上传。
- **商品管理**　商品的增删改查，商品图片上传，支持多规格（尺寸、口味），价格设置，上下架管理。

**订单管理**

- **订单列表**　查看所有订单，支持按状态/时间/订单号搜索筛选。
- **订单详情**　查看订单商品、收货信息、支付信息。
- **订单状态管理**　待支付→已支付→制作中→配送中→已完成/已取消。

**用户管理**

- **小程序用户列表**　查看所有注册用户信息。
- **用户详情**　查看用户订单记录、收货地址等。

轮播图的增删改查，图片上传，排序，启用/禁用。

设置使用条件、有效期、发放数量。

**个人信息管理**

修改个人信息（昵称、手机号等）。上传头像（上传后右上角同步显示）。

**商品模块**

商品列表（支持搜索、筛选、排序）。商品详情（图片展示、规格选择、价格计算）。

- **订单列表（按状态分类**　全部/待支付/待发货/待收货/已完成）。

**用户中心**

个人信息管理（修改信息、上传头像）。收货地址管理（增删改查、设置默认地址）。

- **展示列**　优惠券名称 / 类型：1-满减券 2-折扣券 / 满减金额条件 / 优惠金额或折扣 / 发放总量 / 已领取数量 / 每人限领数量 / 生效时间。

- **展示列**　订单编号 / 用户ID / 收货地址ID / 收货人姓名 / 收货人手机号 / 收货地址 / 订单总金额 / 实付金额。

- **展示列**　分类ID / 商品名称 / 商品描述 / 商品主图 / 商品图片列表（逗号分隔） / 商品价格 / 原价 / 库存。

- **展示列**　微信openid / 昵称 / 头像URL / 手机号 / 性别：0-未知 1-男 2-女 / 状态：1-正常 0-禁用 / 创建时间 / 更新时间。

- **展示列**　用户名 / 密码（BCrypt加密） / 真实姓名 / 头像 / 手机号 / 邮箱 / 状态：1-启用 0-禁用 / 创建时间。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![订单状态流转图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-048/08.jpg)

图片来自项目原始截图、项目文档中的界面图。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
