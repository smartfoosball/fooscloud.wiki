###For [Gizwits](http://www.gizwits.com)
####准备
1. [gservice_sdk_py](https://github.com/gizwits/gservice_sdk_py)

####步骤
1. 安装gservice_sdk
	1. [gservice_sdk_py](https://github.com/gizwits/gservice_sdk_py)
2. 编写一个django的management command用于更新网页端的数据.
	1. [参考class Command](https://github.com/smartfoosball/fooscloud/blob/dev/smartfoosball/management/commands/goals.py)

===

###For [Wechat](http://weixin.qq.com/)
####准备
1. [wechatpy 0.7.2](https://pypi.python.org/pypi/wechatpy/0.7.2)
2. [enum34 1.0.4](https://pypi.python.org/pypi/enum34/1.0.4)
3. [requests 2.5.0](https://pypi.python.org/pypi/requests/2.5.0)

####步骤
1. 编写wechat_echo代码
	1. [参考class WechatEcho](https://github.com/smartfoosball/fooscloud/blob/dev/smartfoosball/views.py)
2. 启用服务器配置
	1. 登录[微信](https://mp.weixin.qq.com)，在开发者中心启用服务器配置。
3. 使用OAUTH方式获取微信用户授权。
	1. 编写OAUTH相关代码[参考def wechat_oauth2](https://github.com/smartfoosball/fooscloud/blob/dev/smartfoosball/views.py)
