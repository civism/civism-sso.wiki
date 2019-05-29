
# 注意
* 该sso项目为前后端分离项目，没有页面，只有接口之间的返回数据交互，登录流程，完全有前端自己控制，sso只控制登录与权限
* 该项目的接口为jsonp接口，支持跨域，所以以/login开头的接口都是jsonp接口
* 除了/login开头的请求不需要登录验证意外，其他的都需要在请求头里面加入token,登录成功后返回的token
# 登录
1. 账号密码登录
* 请求路径 localhost:9999/login/index?userName=admin&password=123456&way=1&callback=hello
* 返回结果：`hello({"success":true,data{"email":"695234456@qq.com","headImgUrl":"http://1234.jpg","id":1,"token":"512de7c101224efd86fa48a8b363c391"}})`
2. 参数说明：
    * way 是登录方式，1默认是账号密码 (必带)
    * callback 是前端jsonp返回的可执行方法，由前端决定 (必带)
    * 其他的参数 都是可变的
3. 其他登录方式
  自由扩展
# 权限验证
* 请求路径：localhost:9999/authorize?url=/civism/index.html
* 效果：验证该用户是否拥有/civism/index.html的请求权限
* 返回结果：
       成功:`{"success":true}`
       失败:`{"errorCode": "C10","errorMsg": "登陆过期","success": false}`
* 用途：在需要接入sso项目里面，添加filter，拦截所有请求后端的数据接口，先走该接口判断是否由权限，达到鉴权的目的
# 获取菜单
 如果菜单是根据用户权限来渲染的：
  * 请求路径：localhost:9999/login/getMenus?hostName=www.baidu.com&callback=getMenus
  * 效果：获取该网站的菜单
  * 返回结果：jsonp格式
如果菜单对于所有用户来说都是一样：
  * 前端写死
  * 后端固定返回  两种方式选择其中一个就行
# 说明
1. 选用login下面接口都是支持跨域，选择的是jsonp方式，如果不需要跨域，是不需要callback参数以及返回格式可以是json
2. token是登录成功后返回，时间限制30分钟，数据请求是会刷新token的有效期
3. 多个网站也只需要一次性登录，不需要多次登录
4. 该项目是json格式的sso，没有页面可言，有的只是错误码，所以跳转全由前端决定，sso只需要做登录验证和鉴权
5. 该sso接入其他登录方式，只需要改变way的值已经验证登录的接口
# 联系方式 
QQ邮箱：695234456@qq.com 有bug可以联系我