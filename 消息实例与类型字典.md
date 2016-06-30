# 消息类型(type)字典
<p>数据类型 integer</p>
<p>系统预留消息类型取值如下：</p>
<table>
<tr><th>值</th><th>含义</th><th>描述</th></tr>
<tr><td>0</td><td>打开会话</td><td>成功创建连接后，5秒内必须要发送此类型请求打开会话，否则将被断开</td></tr>
<tr><td>1</td><td>普通聊天</td><td>此类型消息用于1对1聊天场景</td></tr>
<tr><td>2</td><td>群聊</td><td>此类型消息用于1对多聊天场景</td></tr>
<tr><td>3</td><td>状态同步</td><td>可以实现消息的事件同步，例如：已送达、已读 等</td></tr>
<tr><td>4</td><td>系统消息</td><td>服务端返回给客户端的通知</td></tr>
<tr><td>5</td><td>RTP拨号</td><td>P2P服务拨号</td></tr>
<tr><td>6</td><td>暂无</td><td>预留</td></tr>
<tr><td>7</td><td>订阅</td><td>发布/订阅</td></tr>
</table>

# 消息实例
<p>以下所有实例中，都未标出结束符，在具体交互时，会在消息结尾处增加结束符</p>
<p>例如：</p>
<pre><code>"{\"enve\":{\"id\":\"xxx\",\"type\":0,\"from\":\"xxx\",\"to\":\"yyy\"},\"vsn\":\"0.0.1\",\"payload\":{...}}\01"</code></pre>
<p>其中"\01"为结束符，客户端在发送消息时要增加结束符，收到消息时也要处理结束符后再进行反序列化。</p>

<p>每个消息都可以用增加 ack=1 的方式来开启可靠传输机制，接收方收到消息后，必须按照规则对消息作出响应</p>
<p>下文中 type=1的消息会演示此流程</p>

### 打开会话  (type=0)
<p>    如果允许匿名登录即关闭认证功能，则会跳过 5、6 两个步骤。</p>

<img src="http://b278.photo.store.qq.com/psb?/V10rUNLY4A9SAR/c7ZGWsabk1ch5Uk2xmSNSfo7wM8K4FBxi*lE.ISNbo0!/b/dOSquaUrIQAA&bo=yQJjAgAAAAADAI8!&t=5&rf=viewer_4" width="514"></img>
<br/>

[打开图片,如果图片无法显示](http://b278.photo.store.qq.com/psb?/V10rUNLY4A9SAR/c7ZGWsabk1ch5Uk2xmSNSfo7wM8K4FBxi*lE.ISNbo0!/b/dOSquaUrIQAA&bo=yQJjAgAAAAADAI8!&t=5&rf=viewer_4)

<br/>

**时序图说明：**

1. app 通过 sdk 向 getserver 服务发起 http 请求获取服务器连接地址；
1. getserver 服务返回当前负载最低的服务器节点供客户端连接；
1. app 连接 emsg_server；
1. app 向 emsg_server 发送 opensession 请求；
1. app_backstage 为 app 自己的后台系统，需要实现《回调接口协议》中的《认证服务》接口，并按要求返回结果； 
1. app_backstage 返回 token 的认证结果；
1. emsg_server 向 app 端返回 opensession 的结果，完成本次登录；



**示例场景描述：**
    <p>消息体模拟 test.com 域用户 cc 用 abc123 这个 token，会根据认证情况，做出相应的回应，具体消息如下（此示例越过getserver步骤）</p>    

**客户端发送：**
<br/>

<pre><code>
{
  "envelope":{
    "id":"1234567890",
    "type":0,
    "jid":"usera@test.com",
    "pwd":"abc123"
  },
  "vsn":"0.0.1"
}
</code></pre>


**服务端返回：**
<table>
<tr><th></th><th>返回值</th></tr>
<tr><td>登录成功</td><td>{"envelope":{"id":"1234567890","type":0},"entity":{"result":"ok","turnserver":{...}},"delay":{"total":N,"packets":[{"envelope":...}]}</td></tr>
<tr><td>登录失败</td><td>{"envelope":{"id":"1234567890","type":0},"entity":{"result":"error","reason":"..."}}</td></tr>
</table>
<p>注意：登录成功时，所有未接收的离线消息，都会随 delay 节点返回给客户端</p>
<p>这时需要客户端按照 此消息的 id 做 ack 响应来确认离线消息是否收到，否则会重复接收</p>
<p>以下是一个登录成功后，得到3条离线消息的实例：</p>
<pre><code>
{
    "envelope": {
        "id": "885e4970-05a9-42f7-852a-f5fc8247c9a0",
        "type": 0
    },
    "entity": {
        "result": "ok",
        "turnserver":{
            "enable":true/false,
            "turn":[
                {
                    "host":"192.168.0.100:3478",
                    "username":"foo",
                    "password":"bar"
                }
            ],
            "stun":[
                {
                    "host":"192.168.0.100:3478",
                    "username":"foo",
                    "password":"bar"
                }
            ]
        }
    },
    "delay": {
        "total": 3,
        "packets": [
            {
                "envelope": {
                    "id": "250f9733-7d92-4b44-9b87-90e9958bd08a",
                    "from": "usera@test.com",
                    "to": "liangchuan@test.com",
                    "type": 1,
                    "ack": 1
                },
                "payload": {
                    "content": "hello___world"
                },
                "vsn": "0.0.1"
            },
            {
                "envelope": {
                    "id": "75a2191a-a882-454b-a619-b9602e318703",
                    "from": "usera@test.com",
                    "to": "liangchuan@test.com",
                    "type": 1,
                    "ack": 1
                },
                "payload": {
                    "content": "hello___world"
                },
                "vsn": "0.0.1"
            },
            {
                "envelope": {
                    "id": "6027a266-333d-467a-af5f-7ecc9b062d09",
                    "from": "usera@test.com",
                    "to": "liangchuan@test.com",
                    "type": 1,
                    "ack": 1
                },
                "payload": {
                    "content": "hello___world"
                },
                "vsn": "0.0.1"
            }
        ]
    }
}
</code></pre>

**失败原因 reason 取值范围 :**
<table>
<tr><th>reason值</th><th>含义</th></tr>
<tr><td>timeout</td><td>规定时间内没有发送 “打开会话” 请求 </td></tr>
<tr><td>fail_type</td><td>第一个请求应该是打开会话请求，即type=0，否则返回此错误</td></tr>
<tr><td>fail_token</td><td>inner_token过期或失效</td></tr>
<tr><td>fail_param</td><td>属性不符合规则</td></tr>
<tr><td>fail_packet</td><td>数据包与协议不符</td></tr>
</table>
           
        

### 普通聊天 (type=1)
<p>下图演示的流程中，包含了对消息可靠传输机制的描述，消息中的 ack 属性可以控制流程走向，当 ack == 1 时，流程中 “4、5”两个步骤才会执行。</p>


<img src="http://a3.qpic.cn/psb?/V10rUNLY4A9SAR/knCg3bs.Pgu6ZFp3XA8nAxGfw*H*HYvG*hV8kzoqZMI!/b/dNGuvKV3FwAA&bo=RAKQAQAAAAADAPI!&t=5&rf=viewer_4" width="514"></img>

**时序图说明：**

1. app_from 为消息发起端，发送 message 给消息服务器；
1. emsg_server 服务器收到消息后给 app_from 回弹一个确认消息，证明消息已经成功到达服务器（下文描述消息格式细节）；
1. emsg_server 服务器将消息路由到 app_to；
1. app_to 为消息接收端，当收到消息时，要按照下文的协议，给 app_from 回复一个确认消息，证明消息已经成功签收；
1. 服务器路由 app_to 的 ack_message 到 app_from ，完成本次消息递送服务。

<!--
**普通聊消息体属性定义：**
<table>
<tr><th>属性</th><th>类型</th><th>说明</th></tr>
<tr><td>id</td><td>string</td><td>消息ID，用UUID保证全局唯一</td></tr>
<tr><td>type</td><td>int</td><td>取值1，表示普通聊天</td></tr>
<tr><td>from</td><td>string</td><td>消息发起人jid</td></tr>
<tr><td>to</td><td>string</td><td>消息接收人jid</td></tr>
<tr><td>body</td><td>string</td><td>消息内容</td></tr>
<tr><td>ext</td><td>map&lt;string,string&gt;</td><td>扩展属性</td></tr>
<tr><td>ct</td><td>long</td><td>时间戳，服务器会修正此值</td></tr>
<tr><td>ack</td><td>int</td><td>当 ack 不等于 1 时，上图中 “4，5” 两个步骤不会执行</td></tr>
</table>
-->

**假设以下场景**

<p>app_from 的 jid=usera@test.com</p>
<p>app_to 的 jid=userb@test.com</p>
<p>userA 要向 userB 发送 “hello world” 的普通聊天消息</p>
<p>并且携带扩展属性 lat 和 lng ，表示坐标</p>
<p>则有如下交互过程：</p>

<p>1. usera 构建如下消息发送给服务器：</p>
<pre><code>
{
  "envelope":{
    "id":"xxxx",
    "type":1,
    "from":"usera@test.com",
    "to":"userb@test.com",
    "ack":1
  },
  "vsn":"0.0.1",
  "payload":{
    "content":"hellow world",
    "attrs":{"lat":"a.a","lng":"b.b"}
  }
}
注意：信封中的 ct 属性，会被服务器重新赋值，所以此处可以不必填写
另外 ack 这个属性不等于1时 为放弃可靠传输，接收方可以不必响应此消息，服务器也不会重复发送。
</code></pre>

<p>2. 服务器：收到id=xxxx 的消息后反馈一个消息给 'usera@test.com'，证明已经到达服务器，如：</p>
<pre><code>
{
  "envelope":{
    "id":"xxxx",
    "from":"server_ack",
    "type":3,
    "ct":"1368410111254"
  },
  "vsn":"0.0.1"
}
其中 type=3 表示此消息为一个状态同步消息；
from=server_ack 可以表明是服务器响应的 ack 消息；
此时 id=xxxx 的消息状态可以显示成 “发送成功”，或者其他自定义值，由客户端自行决定即可。
</code></pre>

<p>3. 服务器将 id='xxxx' 的消息路由到 'userb@test.com'；</p>

<p>4. userb 收到 id='xxxx' 的消息后，做如下回复，响应给服务器（根据ACK属性，由SDK自动完成响应），如：</p>
<pre><code>
{
  "envelope":{
    "id":"xxxx",
    "type":3,
    "from":"userb@test.com",
    "to":"server_ack"
  },
  "vsn":"0.0.1"
}

以上消息应当由SDK自动回复，目的是完成可靠传输，如果需要做消息事件，可以填写正确的 from、to 属性
并且把事件信息放到 payload 属性中，其中属性 payload 的取值可以由收发双方自行定义；
例如可以扩出 正在输入、已接收、已读 等值。
</code></pre>







### 群聊天 (type=2)
<p>下图中简化了保证可靠的机制，实际交互中，会有可靠传输机制；</p>


<img src="http://a3.qpic.cn/psb?/V10rUNLY4A9SAR/yfomaKldwT02ODR*XkOrhHZMwAxBY1wi4VG7o*Ld4HE!/b/dPejuaViGQAA&bo=RQKQAQAAAAADAPM!&t=5&rf=viewer_4" width="514"></img>

**时序图说明：**

1. app_from 为消息发起端，发送 message 给消息服务器；
1. emsg_server 服务器收到消息后给 app_from 回弹一个确认消息，证明消息已经成功到达服务器（下文描述消息格式细节）；
1. emsg_server 服务器通过接口回调 app_backstage 获取群成员；
1. app_backstage 服务器为app的后台系统，返回群成员给 emsg_server；
1. emsg_server 将消息路由给群内每个成员。

**假设以下场景**

<p>app_from 的 jid=usera@test.com</p>
<p>要向 groupid=g1001 的群里发送消息 "hello girls"</p>
<p>则有如下交互过程：</p>

<p>1. usera 构建如下消息发送给服务器：</p>
<pre><code>
{
  "envelope":{
    "id":"xxxx",
    "type":2,
    "from":"usera@test.com",
    "gid":"g1001",
    "ack":1
  },
  "vsn":"0.0.1",
  "payload":{
    "content":"hello girls"
  }
}
注意：信封中的 ct 属性，会被服务器重新赋值，所以此处可以不必填写
另外 ack 这个属性不等于1时 为放弃可靠传输，接收方可以不必响应此消息，服务器也不会重复发送。
其中 gid=g1001 表示消息是发到 groupid 为 g1001 的群里。
</code></pre>

<p>2. 服务器：收到id=xxxx 的消息后反馈一个消息给 'usera@test.com'，证明已经到达服务器，如：</p>
<pre><code>
{
  "envelope":{
    "id":"xxxx",
    "from":"server_ack",
    "type":3,
    "ct":"1368410111254"
  },
  "vsn":"0.0.1"
}
其中 type=3 表示此消息为一个状态同步消息；
from=server_ack 可以表明是服务器响应的 ack 消息；
此时 id=xxxx 的消息状态可以显示成 “发送成功”，或者其他自定义值，由客户端自行决定即可。
</code></pre>

<p>3. 服务器 回调 app 业务后台，获取 g1001 这个群中可以接收消息的人员列表；</p>

<p>4. 假设 userb 为群成员之一，则会收到 id='yyy' 的消息</p>
<pre><code>
{
  "envelope":{
    "id":"yyy",
    "type":2,
    "from":"usera@test.com",
    "to":"userb@test.com",
    "gid":"g1001",
    "ack":1,
    "ct":"1368410111254"
  },
  "vsn":"0.0.1",
  "payload":{
    "content":"hello girls"
  }
}
</code></pre>

<p>5、需做如下回复，响应给服务器（根据ACK属性，由SDK自动完成响应），如：</p>
<pre><code>
{
  "envelope":{
    "id":"yyy",
    "type":3,
    "from":"userb@test.com",
    "to":"server_ack"
  },
  "vsn":"0.0.1"
}
</code></pre>
























### P2P (type=5) 信令服务

**action包涵如下指令**
<table>
<tr><td>invite</td><td>由主叫方发起呼叫</td></tr>
<tr><td>trying</td><td>服务端应答主叫方</td></tr>
<tr><td>ringing</td><td>被叫方振铃,主叫方播放接通的等待音</td></tr>
<tr><td>ok</td><td>被叫方同意接听</td></tr>
<tr><td>ack</td><td>主叫方确认接通</td></tr>
<tr><td>candidate</td><td>双方多次交换候选地址，完成穿透</td></tr>
<tr><td>bye</td><td>挂断已建立的连接</td></tr>
</table>

![](http://7rfl3s.com1.z0.glb.clouddn.com/p2p_seq.bmp)

**假设以下场景**

<p>app_from 的 jid=usera@test.com</p>
<p>app_to 的 jid=userb@test.com</p>
<p>app_from 向 app_to 发起语音连接请求</p>
<p>则有如下交互过程：</p>

<p>1. usera 即主叫方 构建如下消息发送给服务器：</p>
<pre><code>
{
  "envelope":{
    "id":"xxxx",
    "type":5,
    "from":"usera@test.com",
    "to":"userb@test.com"
  },
  "payload":{
    "attrs":{
      "action":"invite"
    }
    "content":"主叫方 sdp 信息"
  }
}
</code></pre>

<p>2、主叫方会收到服务端返回的 trying 指令信息并附带 sid </p>
<pre><code>
{
  "envelope":{
    "id":"xxxx",
    "type":5,
    "from":"server_ack"
  },
  "payload":{
    "attrs":{
      //本次p2p的会话id，标示本次会话
      "sid":"s1818209991113",
      //服务端正在尝试呼叫
      "action":"trying",
      "code":100
    }
  }
}
</code></pre>

<p>3、被叫方接收主叫方发来的 invite 消息，并回复emsg server tring 消息</p>
<pre><code>
收到的 invite 消息被 emsg server 加入了 sid 属性，以标示本次会话
{
  "envelope":{
    "id":"xxxx",
    "type":5,
    "from":"usera@test.com",
    "to":"userb@test.com"
  },
  "payload":{
    "attrs":{
      "action":"invite",
      //本次p2p的会话id，标示本次会话
      "sid":"s1818209991113"
    }
    "content":"主叫方 sdp 信息"
  }
}

收到以上信息后，被叫方回复 emsg server 如下消息
{
  "envelope":{
    "id":"xxxx",
    "type":5,
    "from":"userb@test.com",
    "to":"server_ack"
  },
  "payload":{
    "attrs":{
      //本次p2p的会话id，标示本次会话
      "sid":"s1818209991113",
      //服务端正在尝试呼叫
      "action":"trying",
      "code":100
    }
  }
}
</code></pre>


<p>4、开始呼叫</p>
<pre><code>
如果sid对应的会话有效，则 主叫／被叫 双方都会收到 emsg 发来的 ringing 指令
{
  "envelope":{
    "id":"yyyyyy",
    "type":5,
    "from":"server_ack",
    "to":"usera@test.com / userb@test.com"
  },
  "payload":{
    "attrs":{
      "sid":"s1818209991113",
      //服务端正在尝试呼叫
      "action":"ringing",
      "code":180
    }
  }
}

如果会话无效或超时，主叫方不收消息，被叫方收到 code ＝ 408 的 ringing 消息
408 呼叫超时：在预定时间内无法找到用户
{
  "envelope":{
    "id":"yyyyyy",
    "type":5,
    "from":"server_ack",
    "to":"userb@test.com"
  },
  "payload":{
    "attrs":{
      "sid":"s1818209991113",
      "action":"ringing",
      "code":408
    }
  }
}

</code></pre>

<p>5、被叫同意呼叫时，同步状态到主叫方，并附带被叫方 sdp </p>
<pre><code>
{
  "envelope":{
    "id":"zzzzzz",
    "type":5,
    "from":"userb@test.com",
    "to":"usera@test.com"
  },
  "payload":{
    "attrs":{
      "sid":"s1818209991113",
      "action":"ok",      
      "code":200
    }
    "content":"被叫方 sdp 信息"
  }
}

如果会话无效或超时，主叫方不收消息，被叫方收到 code ＝ 408 的 ok 消息
408 呼叫超时：在预定时间内无法找到用户
{
  "envelope":{
    "id":"zzzzzz",
    "type":5,
    "from":"server_ack",
    "to":"userb@test.com"
  },
  "payload":{
    "attrs":{
      "sid":"s1818209991113",
      "action":"ok",
      "code":408
    }
  }
}

</code></pre>

<p>6、主叫方收到被叫方的sdp信息后，需要发送ack指令来通知被叫方开始进行rtp连接</p>
<pre><code>注意这个消息的 id 要与 action=ok 的消息 id 相同
{
  "envelope":{
    "id":"zzzzzz",
    "type":5,
    "from":"usera@test.com",
    "to":"userb@test.com"
  },
  "payload":{
    "attrs":{
      "sid":"s1818209991113",
      "action":"ack",      
      "code":200
    }
  }
}

如果会话无效或超时，被叫方不收消息，主叫方收到 code ＝ 408 的 ack 消息
408 呼叫超时：在预定时间内无法找到用户
{
  "envelope":{
    "id":"zzzzzz",
    "type":5,
    "from":"server_ack",
    "to":"usera@test.com"
  },
  "payload":{
    "attrs":{
      "sid":"s1818209991113",
      "action":"ack",
      "code":408
    }
  }
}

</code></pre>

<p>7、开始通过 P2P 通道进行 RTP 数据传输 </p>
<pre><code>
此时双方可能会频繁交换 candidate 信息，用以下报文交换
{
  "envelope":{
    "id":"uuid",
    "type":5,
    "from":"usera@test.com",
    "to":"userb@test.com"
  },
  "payload":{
    "attrs":{
      "sid":"s1818209991113",
      "action":"candidate"
    },
    "content":"candidate 内容"
  }
}

</code></pre>
<p>8、断开连接，任何一方均可发起断开请求 </p>
<pre><code>
假设 usera 主动断开一个已建立的连接，则发送如下信息给 userb
{
  "envelope":{
    "id":"mmmmmm",
    "type":5,
    "from":"usera@test.com",
    "to":"userb@test.com"
  },
  "payload":{
    "attrs":{
      "sid":"s1818209991113",
      "action":"bye"
    }
  }
}

此时 userb 要回复一个同样的消息附带 code＝200 这个属性以确认连接断开
{
  "envelope":{
    "id":"mmmmmm",
    "type":5,
    "from":"userb@test.com",
    "to":"usera@test.com"
  },
  "payload":{
    "attrs":{
      "sid":"s1818209991113",
      "action":"bye",
      "code":200
    }
  }
}

注意：以上两次 bye 指令的交互中 envelope.id 属性的值是相同的
</code></pre>