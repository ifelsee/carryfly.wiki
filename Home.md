# **Welcome to the carryfly wiki!**

# **系统管理员[Admin]**
### 属性:
> 
  - [x] id [`aid`]
  - [x] 名字 [`ausrname`]
  - [x] 密码 [`apwd`]
  - [x] 邮箱 [`aemail`]
  - [x] 创建时间 [`createTime`]

### 方法:
>
  - [x] @删除商品 [`delGoods()`]
  - [x] @查看商品列表 [`listGoods()`]
  - [x] @管理买家列表 

# **商家[Seller]**  `[餐厅，超市，奶茶店，快递]`
### 属性:
> 
  - [x] 用户名 [`susername`]
  - [x] 密码 [`spwd`]
  - [x] 创建时间 [`createTime`]
  - [x] 名字 [`sname`]
  - [x] 地址 [`saddr`]
  - [x] 联系电话 [`sphone`]
  - [x] 商店信息 [`sinfo`]

### 方法:
>
  - [x] @添加商品 [`addGoods()`]
  - [x] @编辑商品信息 [`updateGoods()`]
  - [x] @删除商品 [`delGoods()`]
  - [x] @查看商品列表 [`listGoods()`]
  - [x] @编辑信息 [`sinfoEdit()`]
  - [x] @推送
  - [ ] @查看买家信息 

---

# **商品 [Goods]**
### 属性
>
  - [x] 用户名 [`gusername`]
  - [x] 密码 [`gpwd`]
  - [x] 创建时间 [`createTime`]
  - [x] 名字 [`gname`]
  - [x] 价格 [`gprice`]
  - [x] 分类 [`gtype`]
  - [x] 顺带费 [`gtip`]
  - [x] 库存 [`gstock`]

---

# **用户 [User]**
### 属性
>
  - [x] 用户名 [`uusername`]
  - [x] 密码 [`upwd`]
  - [x] 创建时间 [`createTime`]
  - [x] 姓名 [`uname`i
  - [x] 地址 [`uaddr`] `楼号,楼层,宿舍号`
  - [x] 手机号 [`uphone`]
  
### 方法
>
  - [x] @查看推送消息 [`getPushMsg()`]
  - [x] @查看任务状态消息 [`getTaskMsg()`]
>
*求带* 私有方法
  - [x] @选择商品 [`getGoodsList()`]
  - [x] @发布任务 [`makeTask()`]
  - [x] @编辑任务 [`updateTask()`]
  - [x] @撤销任务 [`delTask()`]
  - [x] @查看历史任务 [`listTask()`]
>
*带飞* 私有方法
  - [x] @查看任务列表 [`getTaskList()`]
  - [x] @接收任务 [`acceptTask()`]
  - [x] @放弃任务 [`abandonTask()`]
  - [x] @查看历史记录 [`listDone()`]

---

# **任务 [Task]**
###属性
>
  - [x] id [`tid`]
  - [x] 创建时间 [`createTime`]
  - [x] 状态 [`tstatus`]（未接收，接收，完成，未完成）
  - [x] 顺带费 [`ttip`]
  - [x] 购物车信息 [`tcarInfo`]
  - [x] 发布人 [`tmaker`]
  - [x] 接收人 [`tporter`]