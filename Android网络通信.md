
#Android网络通信
大多数Android应用都要实现网络通信，通过HTTP/HTTPS协议实现与后台服务器的通信，从而实现更加丰富的功能。因此，网络通信模块就成了Android应用中非常重要的模块之一，也是很多公司招聘Android工程师时考察的一个重要内容。本文主要对Android平台提供的网络通信机制进行介绍。
Android中提供了两种实现HTTP通信的方式，分别是HttpURLConnection和HttpClient；其中HttpURLConnection是Java标准库中java.net中的一员，但是其封装比较简单，在需要高级功能时，使用起来会比较麻烦，比如访问重定向、会话、cookie的处理等；HttpClient是Apache提供的开源库，该库封装了很多高效的、最新的、功能丰富的工具包，是很不错的开源库。这两种方式都支持HTTPS协议、以流的形式上传和下载、连接池、IPv6、设置超时时间等。

##1. HttpClient的用法
###1.1 简单使用
		
	HttpClient httpClient = new DefaultHttpClient();
	HttpGet httpGet = new HttpGet("http://localhost/");
	HttpResponse response = httpClient.execute(httpGet);
	HttpEntity entity = response.getEntity();
	if(entity != null){
		InputStream inputStream = entity.getContent();
		int num;
		byte[] tmp = new byte[2048];
		while((num = inputStream.read(tmp)) != -1){
		}
	}
		
###1.2 封装Get请求(封装请求参数)
	
	List<NameValuePair> params = new ArrayList<NameValuePair>();
	params.add(new BasicNameValuePair("q", "httpclient"));
	params.add(new BasicNameValuePair("aq", "f"));
	URI uri = URIUtils.createURI("http", "www.baidu.com", -1, "/search", URLEncodedUtils.format(params, "utf-8"), null);
	HttpGet httpGet = new HttpGet(uri);

	/** 上述代码与下面的代码等价 **/
	HttpGet httpGet = new HttpGet("http://www.baidu.com/search?q=httpclient&aq=f");
	
###1.3 封装Post请求
	
	List<NameValuePair> formParams = new ArrayList<NameValuePair>();
	formParams.add(new BasicNameValuePair("param1", "value1"));
	formParams.add(new BasicNameValuePair("param2", "value2"));
	UrlEncodedFormEntity entity = new UrlEncodedFormEntity(formParams, "utf-8");
	HttpPost httpPost = new HttpPost("http://localhost/action.do");
	httpPost.setEntity(entity);
	
##2. HttpURLConnection的用法
HttpURLConnection是Java标准库中的类，它继承自URLConnection，可用于向指定网站发送GET请求、POST请求。

		URL url = new URL("http://localhost:8080/TestHttpURLConnection/index.jsp");
		HttpURLConnection httpUrlConnection = (HttpURLConnection)url.openConnection();

		/** 设置是否向httpUrlConnection输出，默认false **/
		httpUrlConnection.setDoOutput(true);
		
		/** 设置是否从httpUrlConnection读入，默认true **/
		httpUrlConnection.setDoInput(false);
		
		/** 设置请求方法为GET **/
		httpUrlConnection.setRequestMethod("GET");
		
		/** getOutputStream会隐含地调用httpUrlConnection.connect(); **/
		OutputStream outStream = httpUrlConnection.getOutputStream();
		ObjectOutputStream objOutputStream = new ObjectOutputStream(outStream);
		objOutputStream.writeObject(new String("我是测试数据"));
		objOutputStream.flush();
		objOutputStream.close();	
		InputStream inStream = httpUrlConnection.getInputStream();	
	
>- HttpUrlConnection的connect()函数，实际上只是建立一个与服务器的tcp连接，并没有发送实际的http请求。无论是post还是get请求，http请求实际上直到HttpURLConnection的getInputStream()这个函数里面才正式发送出去。

##发展
> - HttpClient的API数量很多，很难在不破坏兼容性的情况下对它进行升级和扩展，所以目前Android团队对提升和优化HttpClient方面的工作态度并不积极
> 