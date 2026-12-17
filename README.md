# weact

O2O、S2B2C、B2B2C、P2P新零售商城。

## 按页面找源码

项目从 [index.php](index.php) 进入，应用目录为 `APP/`。在 [APP/Modules](APP/Modules/) 下，先按业务选择模块，再对照 `Action` 中的控制器方法和 `Tpl` 中的页面模板。

| 页面 | 控制器方法 | 模板 |
|---|---|---|
| 总店登录 | [Admin · IndexAction::index](APP/Modules/Admin/Action/IndexAction.class.php) | [Index_index.html](APP/Modules/Admin/Tpl/Index_index.html) |
| 分店登录 | [Subbranch · IndexAction::index](APP/Modules/Subbranch/Action/IndexAction.class.php) | [Index_index.html](APP/Modules/Subbranch/Tpl/Index_index.html) |
| 商城订单详情 | [WeMall · OrderAction::orderInfo](APP/Modules/WeMall/Action/OrderAction.class.php) | [Order_orderInfo.html](APP/Modules/WeMall/Tpl/Order_orderInfo.html) |
| 餐饮订单信息 | [CateIndustry · CateOrderAction::orderInfo](APP/Modules/CateIndustry/Action/CateOrderAction.class.php) | [CateOrder_orderInfo.html](APP/Modules/CateIndustry/Tpl/CateOrder_orderInfo.html) |

例如，查找分店登录页时，搜索 `Subbranch/Tpl/Index_index.html` 就能和同名的总店模板区分开。
