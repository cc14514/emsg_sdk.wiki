### EMSG云存储：上传

上传策略：上传策略是资源上传时附带的一组配置设定。通过这组配置信息，七牛云存储可以了解用户上传的需求：它将上传什么资源，上传到哪个空间，上传结果是回调通知还是使用重定向跳转，是否需要设置反馈信息的内容，以及授权上传的截止时间等等。
参照[上传策略](http://developer.qiniu.com/docs/v6/api/reference/security/put-policy.html)

生成上传token（参照[上传凭证](http://developer.qiniu.com/docs/v6/api/reference/security/upload-token.html)）：

<pre>
	String ACCESS_KEY = "eau6doiUgYfcnZiqzWl_xs6amhn5VZ5jC4IPpDwd";
	String SECRET_KEY = "QsSEMBIDMMv3SlVtIrZzLCIDQKjB5N71FdLX8Lwj";
	Mac mac = new Mac(ACCESS_KEY, SECRET_KEY);
	// 请确保该bucket已经存在
	String bucketName = "bucket";
	PutPolicy putPolicy = new PutPolicy(bucketName);
	String uptoken = putPolicy.token(mac);
</pre>
_注意：因为凭证的生成需要用到SecretKey，因此该生成动作不应在不受信任的环境中进行。开发者绝不能将密钥包含在分发给最终用户的程序中，无论是包含在配置文件中还是二进制文件中都会带来非常大的密钥泄漏风险。所以凭证的生成必须在服务端然后发给客户端用。_
参照：[安全机制](http://developer.qiniu.com/docs/v6/api/overview/security.html)

客户端上传文件-Android：
<pre>
	final String key = UUID.randomUUID().toString()；
	PutExtra extra = new PutExtra();
	extra.params = new HashMap<String, String>();
	IO.putFile(uptoken, key, file, extra, new JSONObjectRet() {
		@Override
		public void onProcess(long current, long total) {
		}
		@Override
		public void onSuccess(JSONObject resp) {
			// 上传成功
		}

		@Override
		public void onFailure(QiniuException ex) {
			// 上传失败
		}
	});
</pre>

### EMSG云存储：下载
生成下载链接（参照[下载凭证](http://developer.qiniu.com/docs/v6/api/reference/security/download-token.html)）：
<pre>
	String ACCESS_KEY = "eau6doiUgYfcnZiqzWl_xs6amhn5VZ5jC4IPpDwd";
	String SECRET_KEY = "QsSEMBIDMMv3SlVtIrZzLCIDQKjB5N71FdLX8Lwj";
	String key = "11137_1280x圣诞节.jpg";
	long expire = System.currentTimeMillis()/1000 + 24*60*60;
	String host = "http://bucket.qiniudn.com/";
	String encodedKey = URLEncoder.encode(key, "utf-8");
	String url = host + encodedKey + "?" + "e=" + expire;
		
        byte[] keyBytes = SECRET_KEY.getBytes();           
        SecretKeySpec signingKey = new SecretKeySpec(keyBytes, "HmacSHA1");

        Mac mac = Mac.getInstance("HmacSHA1");
        mac.init(signingKey);
        byte[] rawHmac = mac.doFinal(url.getBytes("utf-8"));
        EncodeUtils.urlsafeEncodeString(rawHmac);
        String encodedSign = EncodeUtils.urlsafeEncodeString(rawHmac);
        
        String downloadToken = ACCESS_KEY + ":" + encodedSign;
        String downloadUrl = url + "&token=" + downloadToken;
</pre>
_注意：因为凭证的生成需要用到SecretKey，因此该生成动作不应在不受信任的环境中进行。开发者绝不能将密钥包含在分发给最终用户的程序中，无论是包含在配置文件中还是二进制文件中都会带来非常大的密钥泄漏风险。所以凭证的生成必须在服务端然后发给客户端用。_
参照：[安全机制](http://developer.qiniu.com/docs/v6/api/overview/security.html)

文件下载的方式可以考虑方式：
客户端上传key，服务端生成下载凭证并组装成http链接，然后重定向到此链接，可以使用很短的过期时间，客户端http组件自动重定向到文件的下载地址并开始下载。

客户端下载文件-Android：
<pre>
	String key = "11137_1280x圣诞节.jpg";
	DefaultHttpClient client = new DefaultHttpClient();
	HttpGet get = new HttpGet("http://222.128.11.38/emsg_manager/static/index.jsp?key=" + encodedKey);

	try {
		String encodedKey = URLEncoder.encode(key, "utf-8");
		HttpResponse response = client.execute(get);
		int code = response.getStatusLine().getStatusCode();
		InputStream is = response.getEntity().getContent();
		String filename = android.os.Environment.getExternalStorageDirectory()+"/1."+getExt(response);
		
		FileOutputStream fos = new FileOutputStream(filename);
		int ch = 0;
		while ((ch = is.read()) != -1) {
			fos.write(ch);
		}
		fos.close();
	} catch (IOException e) {
	}
	
</pre>

### EMSG云存储：图片缩略图
可以在下载链接中添加所需要的图片尺寸等信息，参照[图片处理](http://developer.qiniu.com/docs/v6/api/reference/fop/image/)：
<pre>
	String ACCESS_KEY = "eau6doiUgYfcnZiqzWl_xs6amhn5VZ5jC4IPpDwd";
	String SECRET_KEY = "QsSEMBIDMMv3SlVtIrZzLCIDQKjB5N71FdLX8Lwj";
	String key = "11137_1280x圣诞节.jpg";
	String thumbNail = "imageView/2/w/203/h/203";
	long expire = System.currentTimeMillis()/1000 + 24*60*60;
	String host = "http://bucket.qiniudn.com/";
	String encodedKey = URLEncoder.encode(key, "utf-8");
	String url = host + encodedKey + "?" + thumbNail + "&e=" + expire;
		
        byte[] keyBytes = SECRET_KEY.getBytes();           
        SecretKeySpec signingKey = new SecretKeySpec(keyBytes, "HmacSHA1");

        Mac mac = Mac.getInstance("HmacSHA1");
        mac.init(signingKey);
        byte[] rawHmac = mac.doFinal(url.getBytes("utf-8"));
        EncodeUtils.urlsafeEncodeString(rawHmac);
        String encodedSign = EncodeUtils.urlsafeEncodeString(rawHmac);
        
        String downloadToken = ACCESS_KEY + ":" + encodedSign;
        String downloadUrl = url + "&token=" + downloadToken;
</pre>


