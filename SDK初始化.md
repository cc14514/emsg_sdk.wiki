<pre>

public class DemoApplication extends Application {
    EmsgClient mEmsgClient;

    @Override
    public void onCreate() {
        super.onCreate();
        mEmsgClient = EmsgClient.getInstance();
        mEmsgClient.init(this);
    }

    public EmsgClient getEmsgClient() {
        return mEmsgClient;
    }
}

</pre>