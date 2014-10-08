### HTTP接口协议说明

**统一标准的 输入/输出 完成 webapp 和 emsg 数据交换，协议说明如下**

* 服务URL: 用一个固定的URL互相接收请求，

* webapp 服务 URL
<p>    http://host:port/?body={...} (具体格式由使用方提供)

* 参数名称：body
* 参数结构：json

**输入参数：**
<pre><code>{
  "service":"业务名",
  "method":"方法名",
  "sn":"全局唯一的UUID，用于对应日志",
  "params":{"参数名A":"参数值A","参数名B":"参数值B"}
}
</code></pre>


**<p>参数说明：**
* service: 业务接口注册名，因为URL统一，所以要区别业务类型需要使用此参数；
* method: 具体的业务方法，和 service 参数组合使用，用来区别某个业务的某个方法； 
* sn: <font color='red' >请求流水号，要求全局唯一，建议使用 UUID，用来对应联调的日志；</font>
* params: 供业务方法使用的参数，具体参数内容，参考具体的接口说明；

**<p>返回值说明：**

统一格式的返回，其中 success 标识请求是否成功，返回 true 则 entity 为 object，object 格式由具体的接口定义
返回 false 则表示请求异常，其中 entity 为 exception 信息

<pre><code>{
    "sn":"请求流水号"
    "success": true / false, 
    "entity": object / exception
}</code></pre>
<br/>

**回调接口定义**



**1 离线消息回调**
<p>消息接收人与服务器断开连接时，视为离线状态，此消息以回调的方式返回给接入方；</p>
<p>使用案例：IOS用户把应用退到后台时，无法保持长连接，此时回调接口收到消息后可以用APNS进行推送通知；</p>
<pre><code>
输入参数：其中 params 参数为离线时的数据包，需要后台解析后做相关处理；
{
  "sn": "889955",
  "service": "user_message",
  "method": "offline",
  "params": {
    "envelope": {
      "id": "emsg_main@127.0.0.1_1401331382839448",
      "ack": 1,
      "gid": "g123",
      "from": "usera@test.com",
      "type": 2,
      "ct": "1401331382839",
      "to": "a3@test.com"
    },
    "payload": {
      "content": "hi all"
    },
    "vsn": "0.0.1"
  }
}
输出参数：
成功：
{
  "sn":"889955",
  "success":"true"
}
失败：
{
  "sn":"889955",
  "success":"false",
  "entity":reason/exception
}
</code></pre>

**2 获取群成员回调**
<p>通过群ID获取群内全部成员的回调接口；</p>
<p>使用案例：群成员会缓存在server端，当成员缓存为空时，调用此接口进行初始化；群成员变化时，调用此接口进行同步。</p>
<pre><code>
输入参数：其中 params 参数为离线时的数据包，需要后台解析后做相关处理；
{
  "sn": "9966554",
  "service": "emsg_group",
  "method": "get_user_list",
  "params": {
    "gid":"群ID"
  }
}
输出参数：
成功：
{
  "sn":"9966554",
  "success":"true",
  "entity":["user1","user2","user3",...]
}
失败：
{
  "sn":"9966554",
  "success":"false",
  "entity":reason/exception
}
</code></pre>

**3 认证回调**
<p>使用场景参见认证的时序图</p>
<pre><code>
输入参数：其中 params 参数为离线时的数据包，需要后台解析后做相关处理；
{
  "sn": "789456123",
  "service": "emsg_auth",
  "method": "auth",
  "params": {
    "uid":"xxx",
    "token":"需要认证的身份证明"
  }
}
输出参数：
成功：
{
  "sn":"789456123",
  "success":"true"
}
失败：
{
  "sn":"789456123",
  "success":"false",
  "entity":reason/exception
}
</code></pre>


**功能接口定义**

<!-- 
**1 向emsg_server写入一个TOKEN**
<p>如果用户开启认证功能，则需要通过此接口写入可以认证的TOKEN，</p>
<p>之后客户端用 JID+此TOKEN 做 open_session 操作完成登录认证</p>
<pre><code>
输入参数：其中 params 中的 domain 表示请求登录的域，license 是注册这个域时，由系统产生的，可以在后台得到；
{
  "sn": "9966554",
  "service": "emsg_auth",
  "method": "put_token",
  "params": {
    "domain":"xxx.com",
    "license":"是注册这个域时，由系统产生的，可以在后台得到",
    "token":"一个token，要求在同一个域内的token不能重复"
  }
}
输出参数：
成功：entity 是一个 token 值，客户端使用jid 和此 token 可以完成认证登录
{
  "sn":"9966554",
  "success":"true",
  "entity":"xxx"
}
失败：
{
  "sn":"9966554",
  "success":"false",
  "entity":reason/exception
}
</code></pre>
-->

**1 重新加载群成员**
<p>通过此接口可以控制emsg_server来刷新群成员列表缓存</p>
<p>使用案例：当群成员发生变化时，比如增加或删除成员，此时调用此接口来命令emsg_server同步群成员缓存。</p>
<pre><code>
输入参数：gid 为群ID
{
  "sn": "9966554",
  "service": "emsg_group",
  "method": "reload",
  "params": {
    "domain":"群所在域",
    "license":"是注册这个域时，由系统产生的，可以在后台得到",
    "gid":"群ID"
  }
}
输出参数：
成功：
{
  "sn":"9966554",
  "success":"true",
  "entity":"ok"
}
失败：
{
  "sn":"9966554",
  "success":"false",
  "entity":reason/exception
}
</code></pre>


**2 禁言用户**
<p>通过此接口可以使某个域的用户在规定时间内，禁止发言；</p>
<p>使用案例：想要让 test.com 域的 usera 和 userb 用户 5 分钟内禁止发言时，可以使用此接口。</p>
<pre><code>
输入参数：uid_list 为 要被禁言的用户ID列表； minute 参数为 int 型值，单位分钟；
{
  "sn":"121212",
  "service":"emsg_session",
  "method":"shutup",
  "params":{
    "domain":"test.com",
    "license":"123456",
    "uid_list":["usera","userb"],
    "minute":1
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




**3 黑名单--添加**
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

**4 黑名单--移除**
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

**5 黑名单--获取**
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

**6 当前在线用户数量--获取**
<p>通过此接口可以获取所有域的当前在线用户数量</p>
<p>使用案例：可以用于系统统计和计费相关功能 </p>
<pre><code>
注意：输入参数中，是两种认证方式，如果都传则以 domain+license 方式优先，
在 app端调用时，只传pwd即可完成认证，在用户后台调用时，
需要提供 to 属性的用户对应的域，以及域对应的 license 完成认证
{
  "sn":"121212",
  "service":"emsg_status",
  "method":"get_total_count",
  "params":{
  }
}

输出参数：
成功：
{
  "sn":"121212",
  "success":true,
  "entity":{
    "result":[{
      "domain":"baidu.com",
      "total_count":0
    },{
    "result":[{
      "domain":"google.com",
      "total_count":0
    }
    ]

  }
}

失败：
{
  "sn":"121212",
  "success":"false",
  "entity":reason/exception
}
</code></pre>

**7 重新加载配置**
<p>通过此接口可以在配置项改变后,重新加载</p>
<pre><code>
注意：输入参数中，是两种认证方式，如果都传则以 domain+license 方式优先，
在 app端调用时，只传pwd即可完成认证，在用户后台调用时，
需要提供 to 属性的用户对应的域，以及域对应的 license 完成认证
{
  "sn":"121212",
  "service":"emsg_config_domain",
  "method":"load_domains",
  "params":{[
    "google.com",
    "baidu.com"
  ]}
}

输出参数：
成功：
{
  "sn":"121212",
  "success":true,
  "entity":{
    "result":[{
      "domain":"baidu.com",
      "total_count":0
    },{
    "result":[{
      "domain":"google.com",
      "total_count":0
    }
    ]

  }
}

失败：
{
  "sn":"121212",
  "success":"false",
  "entity":reason/exception
}
</code></pre>

**8 THRIFT接口协议说明：**
<p>通过此接口可以向任何用户发送系统</p>
<p>使用案例：可以用于发送系统消息 </p>
<pre>
<code>
调用thrift的send_process方法:
send_process(license, sn, packet)
其中:
license: 消息对应域的许可
sn: 消息流水号
packet: emsg标准消息
  {
    "envelope":{
      "id":"UUID，要求必须唯一"
      "from":"发送人JID",
      "to":"接收人JID",
      "type":"int型，含义是 消息类型",
      "ack":"int型，0 或空是不必响应，1 必须响应",
      "ct":"13位时间戳，由服务器来补充此值",
      "pwd":"只有当 type=0 时，即 opensession 时，才会使用此属性",
      "gid":"群ID，只在 type=2 时会用到此属性"
    },
    "vsn":"消息版本(预留属性)",
    "payload":{...}
  }

</code>
</pre>