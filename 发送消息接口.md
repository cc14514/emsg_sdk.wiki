所需jar:
<pre>
emsg_inf_push.jar
libthrift-1.0.0.jar
</pre>

示例:
<pre>

import java.util.UUID;

import net.sf.json.JSONObject;

import org.apache.thrift.TException;
import org.apache.thrift.protocol.TBinaryProtocol;
import org.apache.thrift.transport.TSocket;

import com.cc14514.inf.emsg_inf_push.Client;


public class Test {
	/**
	 *  创建消息体串
	 *  
	 * @param sender   发送方
	 * @param receiver 接收方
	 * @param type     消息类型
	 * @param content  消息内容
	 * @param ack      可靠传输
	 * @return
	 */
	private static String buildPacket(String sender, String receiver, int type, String content, int ack) {
		JSONObject packet = new JSONObject();
		
		JSONObject envelope = new JSONObject();
		envelope.put("id", UUID.randomUUID().toString());
		envelope.put("type", type);
		envelope.put("from", sender);
		envelope.put("to", receiver);
		envelope.put("ack", ack);
		packet.put("envelope",envelope);
		
		try {
			packet.put("payload", JSONObject.fromObject(content));
		} catch (Exception e) {
			packet.put("payload", content);
		}
		packet.put("vsn","0.0.1");

		String msg = packet.toString();
		return msg;
	}
	/**
	 * @param args
	 * @throws TException 
	 */
	public static void main(String[] args) throws TException {
		TSocket tSocket = new TSocket("push.lcemsg.com", 4281);
		tSocket.open();
		TBinaryProtocol tbp = new TBinaryProtocol(tSocket);
		Client client = new Client(tbp);
		
		// 许可串
		String licence = "123456";
		
		// 消息序列
		String sn = UUID.randomUUID().toString();
		
		// 消息体
		String content = buildPacket("zhangsan@test.com", "lisi@test.com", 1, "hello", 1);
		
		client.send_process(licence, sn, content);
	}
}

</pre>