## 接口规范
- 包含完整url和返回的json
- 对参数和返回json的每个字段进行解释
- 包含err和msg，err为错误码，msg为结果描述，或者其他具体的返回结果
- 样例：

---
- 获取找回密码的凭证（同时重置密码，修改账号状态为未激活）
* http://127.0.0.1:8000/student/reset/
* POST
* 参数：
    * account： 加密的账号（由后端加密，只能通过邮件链接传递给前端）
* 返回：
    * 成功：
        * JSON: {"err": err, "credential": credential, "account": account}
            * err: 0
            * credential： 凭据
            * account : 无加密的账号
    * 失败：
        * JSON: {"err": err, "msg": msg}
            * err: -4/-1
            * msg: 账号不存在/请求方法错误
