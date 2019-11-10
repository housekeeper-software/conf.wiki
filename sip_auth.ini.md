### 说明
此配置只用于室内机支持云端呼叫的场景。室内机的分机和总机之间的呼叫方式有两种：
```
1.局域网呼叫
  局域网呼叫不依赖于有没有接入互联网，室内分机和总机必须在局域网中能够互相发现，发现的方式在app.ini中有详尽的描述。此刻，当有室外机
  呼入的时候，总机直接通过局域网通知室内分机。室内分机通过内部的私有协议接听呼叫，收发音视频流。
2.云端呼叫
  当室内分机（不管是平板还是手机）位于互联网上，并且不能与总机通过局域网连接，当有室外机呼入的时候，总机通过云端推送呼叫通知到分机。
  分机此刻通过SIP协议向总机发起呼叫请求，总机接收分机呼叫，然后开始应答室外机，最终在二者之间中转媒体流。
```
### 详解
  此项配置就应用于【云端呼叫】，既然是云端呼叫，而且基于SIP和P2P协议，就需要实现配置SIP参数和P2P参数，参数项目有十多项，比较复杂。
  我们没有采用预先配置到设备的方法，而是系统在启动之后，尝试从指定的接口来获取真实的配置。这样，后期的维护和扩展比较容易。
#### [client]
```
  这里是分机获得SIP配置和P2P配置的接口地址，请求这个接口之后，SIP服务器将为此分机创建一个呼叫账号，然后返回全部SIP配置等
[client]
sip_register_server=http://sip.house-keeper.cn/opensip/v2/register
auth_user_name=
auth_user_password=
interval=60

```

#### [proxy]
```
  这里是总机获得SIP配置和P2P配置的接口地址，请求这个接口之后，SIP服务器将为此总机创建一个呼叫账号，然后返回全部SIP配置等
[proxy]
sip_register_server=http://sip.house-keeper.cn/opensip/v2/register
auth_user_name=
auth_user_password=
interval=60
```
### SIP 配置, P2P配置
```
{
    "sip":{
        "session_expires":300, //注册超时时间
        "use_rport":true, 
        "reuse_authorization":true,
        "expire_old_registration_contacts":true,
        "transport":"tcp", //sip通讯协议
        "add_dates":true, //sip头增加日期
        "user_agent":"jxhousekeeper/1.0",  //user agent
        "max_calls":20, //最多同时有20通会话
        "auth":[
            {
                "username":"client_f38e10e893f8e82c49aed50e418d23b5", 
                "userid":"client_f38e10e893f8e82c49aed50e418d23b5",
                "passwd":"bni161tk"
            }
        ],
        "proxy":[
            {
                "proxy":"<sip:47.100.203.26:18888>",
                "identity":"<sip:client_f38e10e893f8e82c49aed50e418d23b5@47.100.203.26:18888>",
                "expires":300
            }
        ]
    },
    "ice":{
        "tuner_server":"",
        "turn_username":"",
        "turn_pwd":"",
        "turn_auth_type":"static",
        "turn_pwd_type":"plain",
        "turn_conn_type":"udp",
        "turn_auth_realm":"",
        "stun_server":"47.100.203.26:18888",
        "enable_loopaddr":true
    }
}
```