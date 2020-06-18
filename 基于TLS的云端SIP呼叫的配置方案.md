### SIP账号注册接口的变更  
标准版地址为： http://sip.house-keeper.cn/opensip/v2/register  
此接口为设备提供SIP 配置和 ICE协议配置参数，返回的是一个JSON格式， 如下所示：  
~~~
{
   "sip":{
      "session_expires":300,
      "use_rport":true,
      "reuse_authorization":true,
      "expire_old_registration_contacts":true,
      "transport":"tcp",
      "add_dates":true,
      "user_agent":"jxhousekeeper/1.0",
      "max_calls":20,
      "auth":[
         {
            "username":"0e255d0e40788d05aedfcfef7d2e6a49",
            "userid":"0e255d0e40788d05aedfcfef7d2e6a49",
            "passwd":"3rojlbve"
         }
      ],
      "proxy":[
         {
            "proxy":"<sip:47.100.203.26:18888>",
            "identity":"<sip:0e255d0e40788d05aedfcfef7d2e6a49@47.100.203.26:18888>",
            "expires":3600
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
~~~  
如果服务器配置了TLS证书，需要增加字段，如下所示：  
~~~
{
   "sip":{
      "session_expires":300,
      "use_rport":true,
      "reuse_authorization":true,
      "expire_old_registration_contacts":true,
      "transport":"tcp",
      "add_dates":true,
      "user_agent":"jxhousekeeper/1.0",
      "max_calls":20,
      "auth":[
         {
            "username":"0e255d0e40788d05aedfcfef7d2e6a49",
            "userid":"0e255d0e40788d05aedfcfef7d2e6a49",
            "passwd":"3rojlbve"
         }
      ],
      "proxy":[
         {
            "proxy":"<sip:47.100.203.26:18888>",
            "identity":"<sip:0e255d0e40788d05aedfcfef7d2e6a49@47.100.203.26:18888>",
            "expires":3600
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
   },
   "cert":{
      "hash":"xxxx",
      "pwd":"1212121212",
      "url":"http://sip.house-keeper.cn/opensip/v2/getcert"
   }
}
~~~  
pwd:就是证书key.pem的口令，明码即可
hash:是将三个证书文件合并做一个md5得到的结果，合并的顺序是：ca证书+user证书+key证书，中间不能添加任何字符。设备端通过MD5检查是否需要更新证书，仅此而已。  
url指向的是下载证书的地址  
旧版本将直接无视新增字段，也不会从服务器更新证书。如果约定是通过TLS连接SIP服务器，则 "transport":"tcp",需要改成 "transport":"tls";   

###  从服务器下载证书  
http://sip.house-keeper.cn/opensip/v2/getcert,请求的方式和参数如同 http://sip.house-keeper.cn/opensip/v2/register  这里可以忽略提交的参数，对于同一台服务器，证书只有一个。  返回的是JSON格式，如下所示：  
~~~
{
   "ca":"xxxxxxxxx",
   "user":"xxxxxxx",
   "key":"xxxxxx"
}
~~~  
证书文件经过base64，直接当作string放在相应的节点，设备端下载之后，再次保存为证书文件。   

### 证书缓存  
终端保存在conf/family_id/目录下。也就是每个家庭独立保存一份证书  
代理保存在conf根目录下  
门禁设备中如果需要用到证书保存在device的私有目录下  

### 异常处理  
如果证书加载失败，则默认使用TCP连接SIP服务器，尽力保证能正常使用。  

### 移动端的SDK接口的更改  
IntercomConfigure.SipConfig 增加一个证书口令的配置项，但是只在测试环境才会通过用户层设置SIP配置，所以目前  
没有遇到使用的场景。  