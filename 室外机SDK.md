### 室外机功能清单  
1. 支持别墅门口机的自动发现机制，如同美国版的别墅门铃
2. 支持传统的SIP呼叫，局域网或者互联网，无服务器模式和有服务器模式
3. 支持VOIP电话网关，可以从室外机拨打住户的手机和固话
4. 提供对串口的读写接口
5. 提供HTTP Server的功能，支持GET,POST功能，可以为其他设备提供文件下载
6. 提供摄像头的过滤接口机制，可以对摄像头画面进行重绘，比如勾画人脸位置

### SDK没有实现的功能
1. 部署和管理接口机制，这个可以由上层实现

### 通话功能
1. SDK提供SIP呼叫和接听，并转发到上层
2. 多会话管理，允许多个会话同时进行，这个由上层根据策略而定  

### 工作模式  
1. 自动发现模式  
~~~
自动发现工作模式与全时通别墅小门铃的工作模式一致，底层使用相同的协议实现，可用于别墅门铃的方案中。
室外机处于自动发现工作模式，基本上不需要预先配置，将设备接入与室内机同一个网络，开启DHCP，获得有效的IP地址即可。  
初始化代码：  
IntercomConfigure.AutoDiscoveryConf discoveryConf = new IntercomConfigure.AutoDiscoveryConf("zhangxingming",
              uid, 5080, 4, "238.18.18.18:61888", 2000, 6000000);
autoDiscovery = new AutoDiscovery(this);
autoDiscovery.start(discoveryConf.toJson());
其中 AutoDiscoveryConf需要谨慎设置：  
did：表示设备唯一ID，可用设备序列号表示  
uid：是本机的SIP号码，可以用设备序列号进行HASH算法可以一串唯一的数字即可
SIP端口，可以设置为5060等，只需要偶数端口即可，一般我们用5060  
type：4，这是确定的，表示别墅门口机  
server：238.18.18.18:61888,这是发现室内机的组播地址，这也是确定的，确保和室内机设置的地址和端口保持一致  
interval:可以设置为2000，表示2s发一个探测包（兼具心跳包的功能）  
timeout：600000，毫秒单位，表示在这个时间内没有收到室内机的回复，认为室内机掉线  

一个家庭环境中，可能有多个别墅门口机，所以，uid，did必须保持唯一。  
如果在网内发现室内机，则可以收到callback： 
void onServerStateChanged(String did, ServerInfo info, boolean online);
did：室内机的设备唯一标识，可用于索引  
ServerInfo：室内机的呼叫信息  
online：标识did所指向的室内机是否掉线  

ServerInfo：
did：室内机唯一ID，应该也是采用的序列号，如果室内机是Pad的话，如果是底座，则为MAC地址，不管如何，都可以唯一标识一台室内机  
uid:室内机的呼叫号码，我们室内机的uid生成规则如同室外机  
port：室内机的呼叫端口  
address：室内机的ip地址  

由ServerInfo，我们可以知道室内机的呼叫号码：<sip:uid@address:port>,或者直接写成uid@address:port即可  
因为室内机一直处于发现状态，如果有多个室内机开启自动发现功能，则可能发现多个室内机，我们可以通过did来区分。  
一般而言，室内机只有一台主机配置名字叫“auto”的设备，如果室内机发现多个室内机的话，就不知道该呼叫谁了。  
在测试的时候，可以支持发现多个，并可以在呼叫时指定任意可用的号码  
如果室内机掉线，则将该室内机从系统中清除即可。直到其重新上线。  

2. P2P SIP工作模式  
这种模式有别于第三种工作模式，不需要配置服务器，也是比较常用的室外机方案。  
在这种模式下，需要配置 IntercomConfigure.SipConfig  
但需要配置的信息极少：
SipConfig.transport = "udp"  
SipConfig.sip_listen_port= 5090
SipConfig.default_contact= "1121212@xxx.xxx.xxx.xxx:5090" , 这里的号码来自于室内机应该配置的房号

3.SIP服务器工作模式  
这时候也是需要配置 IntercomConfigure.SipConfig，但是配置项目较多，在实际使用中，可以配置服务器来部署。  
比如：  
sipConfig.transport = "TCP";
IntercomConfigure.SipProxy proxy = new IntercomConfigure.SipProxy();
proxy.proxy = "<sip:47.100.203.26:18888>";
proxy.identity = "<sip:test001@47.100.203.26:18888>";
sipConfig.proxies.add(proxy);
IntercomConfigure.SipAuth auth = new IntercomConfigure.SipAuth();
auth.userid = "test001";
auth.passwd = "123456";
auth.username = auth.userid;
sipConfig.auths.add(auth);
sipConfig.stun_server = "47.100.203.26:18888";
~~~

### 室外机呼叫室内机  
在自动发现工作模式下，需要通过AutoDiscovery发现室内机的号码来呼叫，其他情况都是通过UI上输入对方号码来呼叫。  

 IntercomMessage message = new IntercomMessage();
    message.setTo(number); //这里是对方的SIP号码，应该按照SIP号码的格式拼接。类似：xxxx@ip:port,或者 <sip:xxx@ip:port>
    message.setCmd(IntercomConstants.kIntercomCommandCall);
    message.setSession_id(IntercomManager.createSessionId()); //用于标识本次会话
    IntercomMessage.SessionBean sessionBean = new IntercomMessage.SessionBean();
    sessionBean.setAudio(true); //是否开启音频
    sessionBean.setVideo(true); //是否开启视频
    sessionBean.setMax_ringing_time(60); //最长振铃时间，超过这个时间室内机无响应，则自动挂断
    sessionBean.setMax_connect_time(2592000);//通话最长时间，秒单位
    IntercomConfigure.SDPAudioFormat audioFormat = new IntercomConfigure.SDPAudioFormat(IntercomConstants.TransportMediaDir.TransportMediaDirEncodingDecoding);
    IntercomConfigure.SDPVideoFormat videoFormat = new IntercomConfigure.SDPVideoFormat(IntercomConstants.TransportMediaDir.TransportMediaDirEncodingDecoding,
            102, 6000, true);

    sessionBean.setAudio_format(IntercomManager.base64(true, audioFormat.toJson()));
    sessionBean.setVideo_format(IntercomManager.base64(true, videoFormat.toJson()));
    message.setSession(sessionBean);
    getIntercomManager().sessionManager.callout(message);

### 响应室内机的查看监控功能  
public void onIntercomMessageToApp(int router, IntercomMessage message)   
if (message.getCmd().equalsIgnoreCase(IntercomConstants.kIntercomCommandInvite)) 标识室内机呼叫  
这时候可以accept, decline，pickup等