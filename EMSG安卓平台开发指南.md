### 总览
EMSG消息服务需要维护一个与服务器端的一个长连接,可以将长连接放在安卓服务(service)中管理,
且可以在应用退出后保持与服务器端的连接.
EMSG在认证后,支持发送文本,图片,语音等消息,
与文本消息不同,图片和语音消息以附件的方式存储,客户端收到消息后根据消息内容去指定的地方取对应文件.

### 所需jar
<a tartget="_blank" href="https://github.com/cc14514/emsg_sdk/tree/master/emsg-sdk-android/libs/emsg_qiniu.jar">emsg_qiniu.jar</a>
* [emsg_qiniu.jar](https://github.com/cc14514/emsg_sdk/tree/master/emsg-sdk-android/libs/emsg_qiniu.jar)
* [emsg_sdk.jar](https://github.com/cc14514/emsg_sdk/tree/master/emsg-sdk-android/libs/emsg_sdk.jar)
* [emsg-tools.jar](https://github.com/cc14514/emsg_sdk/tree/master/emsg-sdk-android/libs/emsg-tools.jar)
* [gson-2.2.4.jar](https://github.com/cc14514/emsg_sdk/tree/master/emsg-sdk-android/libs/gson-2.2.4.jar)

### 管理连接服务:EmsgService
在OnCreate方法中对EmsgClient进行初始化:
IP,端口,设置心跳时间间隔,消息监听器等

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

### 登录认证

<pre>
EmsgService extends Service {
    public void login(String username, String password) {
        // client重新初始化
        if(!client.isClose()){
            client.close();
        }

        //对于android来说，一个网络操作，必须要放到子线程中，做成异步方式
        //否则会有异常;
        new AsyncTask<String, Integer, Void>() {
            @Override
            protected Void doInBackground(String... params) {
                try {
                    client.auth(DataUtil.getFullUid(uid), pwd);
                } catch (Exception e) {
                }
                return null;
            }
        }.execute("");
    }
}
</pre>

登录成功或者失败结果以emsg消息的方式进行通知:
<pre>
/** emsg服务消息监听器 */
public class MyPacketListener implements PacketListener<DefPayload> {

    /**
     * 这里收到的登录消息,成功或者失败，可以广播给登录模块
     */
    @Override
    public void sessionPacket(IPacket<DefPayload> packet) {
        Intent intent = new Intent();
        intent.setAction(ACTION_OPEN_SESSION);
        if ("ok".equals(packet.getEntity().getResult())) {
            intent.putExtra("success", true);
            intent.putExtra("entity", "ok");
        } else {
            intent.putExtra("success", false);
            intent.putExtra("entity", packet.getEntity().getReason());
        }
        sendBroadcast(intent);
    }
}
</pre>

### 发送消息
<pre>
    消息体可以分为两部分:属性集和内容

    属性集为可选,主要用于传输图片,音频等格式信息,此时内容则此图片,音频的链接
    属性集为自定义,可随意添加,比如:
    // 可用"Content-type"定义消息类型
    "Content-type":"text",
    // 可用"Content-length"定义音频长度
    "Content-length":"12"
    // 可用"Image-width"定义图片宽度
    "Image-width":"120"

    内容为必选,如果为文本消息,内容即为消息内容
    
    public class EmsgService extends Service {

        ...........

        /**
         * 发消息方法，返回消息ID
         * @param receiver 消息接收者
         * @param content 消息内容
         * @param attrs 消息属性集
         * @return 消息ID
         */
        public String send(String receiver,String message, Map<String, String> attrs) throws Exception {
            to = DataUtil.getFullUid(to);
            IPacket<DefPayload> packet = new DefPacket(receiver, message, type, server_ack, attrs);
            String messageId = packet.getEnvelope().getId();
            client.send(packet);
            return messageId;
	}

        ..........
    }
</pre>

### 发送文本消息
<pre>
    获取emsgService对象后直接调用发送方法即可:
    emsgService.send("zhangsan", "你好!", null);
</pre>

### 发送图片消息
1,上传图片
<pre>
    可以使用UploadTask类异步上传文件:
    UploadTask uploadTask = new UploadTask(context);
    uploadTask.upload(filename, new UploadTaskCallback() {
        /**
         * 上传成功后回调
         * 
         * 
         */
        @Override
        public void onSuccess(String key) {
        }

        /**
         * 上传失败后回调
         * 
         * 
         */
        @Override
        public void onFailure() {
        }

    });
</pre>

2,上传图片成功后,发送链接信息到emsg服务器
<pre>
    new UploadTaskCallback() {

        /**
         * 上传成功后回调
         * 
         * 
         */
        @Override
        public void onSuccess(String key) {
            Map<String,String> attrs = new HashMap<String, String>();
            attrs.put("Content-type", "image"); // 设置消息类型为图片
            emsgService.send("zhangsan", key, attrs);
        }
    }
</pre>

### 发送语音消息
1,上传语音文件
<pre>
    和上传图片相同
</pre>
2,上传成功后,发送链接信息到emsg服务器
<pre>
    new UploadTaskCallback() {

        /**
         * 上传成功后回调
         * 
         * 
         */
        @Override
        public void onSuccess(String key) {
            Map<String,String> attrs = new HashMap<String, String>();
            attrs.put("Content-type", "audio"); // 设置消息类型为语音
            attrs.put("Content-length", "3");   // 设置语音的长度为3秒
            emsgService.send("zhangsan", key, attrs);
        }
    }

</pre>


### 接收消息
<pre>
    /** emsg服务消息监听器 */
    public class MyPacketListener implements PacketListener<DefPayload> {

        .................

        /**
         * 这里收到消息后，广播给各个控件，分别显示在对话窗口和通知栏
         */
        @Override
        public void processPacket(IPacket<DefPayload> packet) {
            Map<String, String> attrs = packet.getPayload().getAttrs();
            if (attrs != null) {
                String contentType = attrs.get("Content-type");
                if ("image".equals(contentType)) {
                     // 图片消息
                } else if ("audio".equals(contentType)) {
                     // 语音消息
                } else {
                     // 文本消息
                }
            }
            String content = packet.getPayload().getContent();
        }
	
    }
</pre>

### 下载图片
<pre>

    使用DownloadTask.download方法
    /**
     * @param key       文件链接
     * @param filename  文件名
     * @param thumbnail 是否缩略图
     * @param callback  下载回调函数
     */
    void download(String key, final String filename, boolean thumbnail, DownloadTaskCallback callback);

    示例下载图片缩略图:
    String key = packet.getPayload().getContent();
    new DownloadTask().download(key, filename, true, new DownloadTaskCallback() {
        /**
         * 下载成功后调用
         */
        public void onSuccess(String filename) {
            // 下载成功,更新UI
        }
                     
        /**
         * 下载失败后调用
         */
        public void onFailure() {
            // 下载失败
        }
    });
</pre>

### 下载语音
<pre>
同下载图片
</pre>

### 接收离线消息
<pre>
/** emsg服务消息监听器 */
public class MyPacketListener implements PacketListener<DefPayload> {
    ......

    /**
     * 此方法接收离线消息，为一个列表
     */
    @Override
    public void offlinePacket(List<IPacket<DefPayload>> packets) {
        try {
            for (IPacket<DefPayload> packet : packets) {
                // TODO: 处理离线消息
            }
        } catch (Exception e) {
            Log.e(tag, "offline message: " + e.getMessage());
        }
    }

    ......
｝

</pre>

### 网络连接
<pre>
在网络断开后启动自动定时重连功能本身没有问题，但是用在手机移动端就会耗费大量的电能，因此是不可取的，
可在EmsgService中注册网络状态监听器：

EmsgService extends Service {

    @Override
    public void onCreate() {
        .......

        this.registerReceiver(new BroadcastReceiver() {

            @Override
            public void onReceive(Context arg0, Intent arg1) {
                ConnectivityManager connectivity = (ConnectivityManager) getSystemService(Context.CONNECTIVITY_SERVICE);
                NetworkInfo activeNetwork = connectivity.getActiveNetworkInfo();
                boolean isConnected = (activeNetwork != null && activeNetwork.isConnectedOrConnecting());
                if (isConnected) {
                    if (state == CONNECT) {
                        try {
                            // 如果网络断开之前的状态为已登录，网络重新连接后，进行登录认证
                            login(uid, pwd);
                        } catch (Exception e) {
                        }
                    }
                } else {
　　　　　　　　　　　　　　　　　　　　// 网络断开后，禁止自动重连
                    client.close();
                }
            }
        }, new IntentFilter(ConnectivityManager.CONNECTIVITY_ACTION));
    }

    ......

}
</pre>