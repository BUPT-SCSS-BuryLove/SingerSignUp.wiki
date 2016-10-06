后台文件位于./API/中。

### signIn.php

每次访问时请求这个页面，用post方法发送学号和密码，成功或者查无此人则建立session并写入studentID。

输入

```
{
    "studentID":"学号",
    "pwd":"sha256密码"
}
```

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

查无此人或者密码为空则返回

```
{
    "result":"NewUser"
}
```

### post.php

这个文件用于收集数据。每次可发送一项或多项数据，会返回数据保存情况。会根据session中的studentID定位信息保存的位置。

接受的数据：

```
{
    "studentID":"学号",
    "pwd":"sha256密码",
    "campus":"校区",
    "school":"学院,网络空间安全学院，软件学院，数字媒体与艺术设计学院，公共管理学院",
    "name":"姓名",
    "gender":"性别，男，女",
    "contact":"联系方式",
    "college_class":"班级",
    "title":"表演曲目",
    "noMusic":"是否清唱,1, 0",
    "type":“是否团体,single, team",
    "teamName":"队名",
    "teamPeople":"参赛人数",
    "teamInfo":"队伍详细信息"
}
```

如果未登录，返回

```
{
    "status":"Forbidden"
}
```

如果成功，返回

```
{
    "status":"Succeeded"
}
```

如果失败，返回

```
{
    "status":"Failed"
}
```

失败后应当在js中重试提交几次再报错。

### file.php

用于上传文件。会根据session中的token确定位置。文件保存位置会写入数据库中。成功返回`Succeeded`，失败返回`Failed`。