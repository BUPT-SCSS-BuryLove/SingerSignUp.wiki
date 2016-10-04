后台文件位于./API/中。

### signIn.php

每次访问时请求这个页面，用post方法发送学号和密码，成功活着查无此人则建立session并写入临时toekn。

成功返回

```
{
    "result":"Succeeded"
}
```

密码错误则返回

```
{
    "result":"Failed"
}
```

查无此人则返回

```
{
    "result":"NewUser"
}
```

### post.php

