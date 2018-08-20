
# 注意
* 该sso项目为前后端分离项目，没有页面，只有接口之间的返回数据交互，登录流程，完全有前端自己控制，sso只控制登录与权限
* 该项目的接口为jsonp接口，支持跨域，所以以/login开头的接口都是jsonp接口
* 除了/login开头的请求不需要登录验证意外，其他的都需要在请求头里面加入token,登录成功后返回的token
# 登录
1. 账号密码登录
请求路径 localhost:9999/login/index?userName=admin&password=123456&way=1&callback=hello
返回结果：`hello({"success":true,data{"email":"695234456@qq.com","headImgUrl":"http://1234.jpg","id":1,"token":"512de7c101224efd86fa48a8b363c391"}})`
参数说明：
    * way 是登录方式，1默认是账号密码 (必带)
    * callback 是前端jsonp返回的可执行方法，由前端决定 (必带)
    * 其他的参数 都是可变的
2.其他登录方式
  自由扩展
# 权限验证
 请求路径：localhost:9999/authorize?url=/civism/index.html
 效果：验证该用户是否拥有/civism/index.html的请求权限
 返回结果：
       成功:`{"success":true}`
       失败:`{"errorCode": "C10","errorMsg": "登陆过期","success": false}`
