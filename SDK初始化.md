<pre>

/**
 * DemoApplication 名称可根据项目具体情况修改 ，但是不要忘记在AndroidManifest.xml 的<applicaion>
 * 节点下注册android:name=""
 */
public class DemoApplication extends Application {
    EmsgClient mEmsgClient;

    @Override
    public void onCreate() {
        super.onCreate();
        // 初始化消息服务引擎
        mEmsgClient = EmsgClient.getInstance();
        mEmsgClient.init(this);
    }

    public EmsgClient getEmsgClient() {
        return mEmsgClient;
    }

</pre>