 ## Welcome to the FoodShop用户端 wiki!

### 一、需求文档: 包含所有页面的需求说明文档
> [点击访问功能文档](https://github.com/exp-express/hi-user/wiki/%E7%94%A8%E6%88%B7%E7%AB%AFh5%E7%9A%84%E5%90%84%E9%A1%B5%E9%9D%A2%E9%9C%80%E6%B1%82%E8%BE%93%E5%87%BA)

### 二、业务规划模块拆分：
按业务场景的功能模块拆分多个spa维护（spa && mpa混合结构）
  * 售前模块（产生订单前的所有展示售卖页面）
  * 订单模块（从确认订单到订单详情页面）
  * 个人中心模块（个人中心为入口的所有功能页面）
  * 登录模块（login页面）

### 三、单独处理业务模块点:
1. 货币系统:
* 利用虚拟货币贯穿整体的购买流程
* 具体方案wiki：[货币系统文档](https://github.com/exp-express/hi-user/wiki/%E7%BD%91%E7%AB%99%E8%B4%A7%E5%B8%81%E7%B3%BB%E7%BB%9F---%E9%A4%90%E5%B8%81)
2. less全局控制:
> [note]建议尽量使用全局的css类，如果没有可以增量添加以便之后使用
* reset.less        重置元素默认样式
* common-style.less 全局通用的css类
* variables.less    全局主题色定义
3. 自动化代码校验
* eslint
* husky
* lint-staged

### 四、使用到的三方api
腾讯地图定位：
* 精准定位：https://lbs.qq.com/webApi/component/componentGuide/componentGeolocation (mac chrome不可用，用ip定位做降级处理)
* IP模糊定位：https://lbs.qq.com/service/webService/webServiceGuide/webServiceIp


