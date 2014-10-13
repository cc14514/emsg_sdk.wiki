# 总览
EMSG消息服务需要维护一个与服务器端的一个长连接,可以将长连接放在安卓服务(service)中管理,
且可以在应用退出后保持与服务器端的连接.
EMSG在认证后,支持发送文本,图片,语音等消息,
与文本消息不同,图片和语音消息以附件的方式存储,客户端收到消息后根据消息内容去指定的地方取对应文件.

### 所需jar
....

### 管理连接服务:EmsgService
在OnCreate方法中对EmsgClient进行初始化:
IP,端口,设置心跳间隔,消息监听器等

<pre>
EmsgService extends Service {
	private EmsgClient client;
	// emsg 服务主机ip
	private String ip = "";
	// emsg 服务端口
	private int port = 2736;

	@Override
	public void onCreate() {
		super.onCreate();
		client = new EmsgClient<DefPayload>(ip, port);
		receiver = new Receiver();

		client.setProvider(new DefProvider());
		client.setHeartBeat(heart_beat);
		client.setPacketListener(new MyPacketListener());
	}

	......

}

</pre>

### 登录