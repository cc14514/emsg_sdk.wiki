### 获取黑名单列表
<p>通过此接口可以添加黑名单，以便阻止 from 向 to 发送消息</p>
<p>使用案例：userb 想要查看自己的黑名单列表，假设用户在域 test.com 上 </p>
<pre><code>
注意：输入参数中，是两种认证方式，如果都传则以 domain+license 方式优先，
在 app端调用时，只传pwd即可完成认证，在用户后台调用时，
需要提供 to 属性的用户对应的域，以及域对应的 license 完成认证
{
  "sn":"121212",
  "service":"emsg_black_list",
  "method":"fetch",
  "params":{
    "domain":"test.com",
    "license":"123456",
    "pwd":"app登录时的 token",
    "to":"userb@test.com"
  }
}

输出参数：
成功：
{
  "sn":"121212",
  "success":true,
  "entity":[
    {"jid":"usera@test.com","ct":"2014-07-23T18:48:02.583606+08:00"},
    ...
  ]
}

失败：
{
  "sn":"121212",
  "success":"false",
  "entity":reason/exception
}
</code></pre>
示例代码：

<pre>
BlackList blackList = new BlackList();
List&lt;Map&lt;String,String>> list = blackList.fetch("userb@test.com", "123123");
// 对黑名单进行遍历
for (Map<String, String> map: list) {
	String jid = map.get("jid");
	...
}
</pre>

### 黑名单--添加
<p>通过此接口可以添加黑名单，以便阻止 from 向 to 发送消息</p>
<p>使用案例：userb 想要阻止 usera 向其发言时，调用此接口，假设用户在域 test.com 上 </p>
<pre><code>
输入参数：以下输入的意思是，将 from 对应的用户加入到 to 对应的用户的 黑名单 中；

注意：输入参数中，是两种认证方式，如果都传则以 domain+license 方式优先，
在 app端调用时，只传pwd即可完成认证，在用户后台调用时，
需要提供 to 属性的用户对应的域，以及域对应的 license 完成认证
{
  "sn":"121212",
  "service":"emsg_black_list",
  "method":"append",
  "params":{
    "domain":"test.com",
    "license":"123456",
    "pwd":"app登录时所用的token",
    "from":"usera@test.com",
    "to":"userb@test.com"
  }
}

输出参数：
成功：
{
  "sn":"121212",
  "success":"true",
  "entity":"ok"
}
失败：
{
  "sn":"121212",
  "success":"false",
  "entity":reason/exception
}
</code></pre>
示例代码：

<pre>
BlackList blackList = new BlackList();
blackList.append("usera@test.com", "userb@test.com", "123123");
</pre>

### 黑名单--移除
<p>通过此接口可以添加黑名单，以便阻止 from 向 to 发送消息</p>
<p>使用案例：usera 在 userb 的黑名单中，userb 想要允许 usera 向其发言时，调用此接口，假设用户在域 test.com 上 </p>
<pre><code>
注意：输入参数中，是两种认证方式，如果都传则以 domain+license 方式优先，
在 app端调用时，只传pwd即可完成认证，在用户后台调用时，
需要提供 to 属性的用户对应的域，以及域对应的 license 完成认证
{
  "sn":"121212",
  "service":"emsg_black_list",
  "method":"remove",
  "params":{
    "domain":"test.com",
    "license":"123456",
    "pwd":"app登录时的 token",
    "from":"usera@test.com",
    "to":"userb@test.com"
  }
}

输出参数：
成功：
{
  "sn":"121212",
  "success":"true",
  "entity":"ok"
}
失败：
{
  "sn":"121212",
  "success":"false",
  "entity":reason/exception
}
</code></pre>

示例代码：

<pre>
BlackList blackList = new BlackList();
blackList.remove("usera@test.com", "userb@test.com", "123123");
</pre>