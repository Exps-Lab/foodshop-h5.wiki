 ## Welcome to the hi-user wiki!

### 一、功能文档: 这是各页面的功能说明文档
> [点击访问功能文档](https://github.com/exp-express/hi-user/wiki/%E7%94%A8%E6%88%B7%E7%AB%AFh5%E7%9A%84%E5%90%84%E9%A1%B5%E9%9D%A2%E9%9C%80%E6%B1%82%E8%BE%93%E5%87%BA)

### 二、TODOLIST
优先级：0（高）,1（中）,2（低）

1：按页面拆分：
- `**入口**`
- [x] 站点首页
- `**定位相关**`
- [x] 个人定位聚合页(选择收获地址页)。包含搜索添加临时收货地址，我的固定收货地址列表，切换城市入口
- [x] 城市定位页
- [ ] <del>输入搜索详细定位页</del> 变成搜索列表弹层
- [x] 搜索附近商家或商品页

- `**登录相关**`
- [X] 登录注册页
- [ ] 重置密码页（暂时不处理）

2：暂时按功能模块拆分多个spa维护（spa && mpa混合结构）
  * 售前模块（产生订单前的所有展示售卖页面）
  * 订单模块（从确认订单到订单详情页面）
  * 个人中心模块（个人中心为入口的所有功能页面）
* 登录模块（login页面）

### 三、单独模块点:
1. less全局控制:
> [note]建议尽量使用全局的css类，如果没有可以增量添加以便之后使用
* reset.less        重置元素默认样式
* common-style.less 全局通用的css类
* variables.less    全局主题色定义
2. 自动化代码校验
* eslint
* husky
* lint-staged

### 四、使用到的三方api
腾讯地图定位：
* 精准定位：https://lbs.qq.com/webApi/component/componentGuide/componentGeolocation (mac chrome不可用，用ip定位做降级处理)
* IP模糊定位：https://lbs.qq.com/service/webService/webServiceGuide/webServiceIp


