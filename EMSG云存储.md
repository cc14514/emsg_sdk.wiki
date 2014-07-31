上传

上传策略：参照[上传策略](http://developer.qiniu.com/docs/v6/api/reference/security/put-policy.html)

生成上传token：

<pre>
	String ACCESS_KEY = "eau6doiUgYfcnZiqzWl_xs6amhn5VZ5jC4IPpDwd";
	String SECRET_KEY = "QsSEMBIDMMv3SlVtIrZzLCIDQKjB5N71FdLX8Lwj";
	Mac mac = new Mac(ACCESS_KEY, SECRET_KEY);
	// 请确保该bucket已经存在
	String bucketName = "lanzise";
	PutPolicy putPolicy = new PutPolicy(bucketName);
	String uptoken = putPolicy.token(mac);
</pre>
_注意：因为凭证的生成需要用到SecretKey，因此该生成动作不应在不受信任的环境中进行。开发者绝不能将密钥包含在分发给最终用户的程序中，无论是包含在配置文件中还是二进制文件中都会带来非常大的密钥泄漏风险。建议在服务端生成发给客户端用。_
参照：[安全机制](http://developer.qiniu.com/docs/v6/api/overview/security.html)

客户端上传文件-Android：

<pre>
	final String key = UUID.randomUUID().toString() + "/" + file.getName(); // 自动生成key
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