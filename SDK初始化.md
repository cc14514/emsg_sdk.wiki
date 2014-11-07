<pre>

        // 服务器主机地址
        String host = "222.128.11.38";
        // 服务器主机端口
        int port = 4222;

        EmsgClient<DefPayload> emsgClient = new EmsgClient<DefPayload>(host, port);
        emsgClient.setProvider(new DefProvider());

        // 客户端心跳间隔时间
        emsgClient.setHeartBeat(1000 * 10);
        // 客户端接收消息监听器
        emsgClient.setPacketListener(new PacketListener<DefPayload>() {

            @Override
            public void processPacket(IPacket<DefPayload> packet) {
            }
        });
</pre>