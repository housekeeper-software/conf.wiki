### 摄像头分类
1. type=0    
   表示是一个独立的IPC，配置的时候需要提供如下信息：  
   "type":0  
   "did":"摄像头品牌:ip" ,类似: DAHUA:192.168.1.100  
   "alias":"前院", 一般用来表示摄像头所在位置，可以给用户阅读  
   "ipc_brand":"DAHUA"，IPC品牌。这个很关键，我们只能支持经过对接过的IPC  
   "service_url":"192.168.1.100", 表示摄像头的地址  
   "username": IPC账号  
   "password":IPC密码  
   "audio":是否支持音频，true/false  
   "video_format":"xxx", 摄像头视频格式规范，如果不提供，系统将用默认的，如果提供，请base64编码  
   "audio_format":"xx"，IPC 音频格式规范，如果不提供，系统将用默认的。如果提供，请base64编码  
2. type=2  
   表示是NVR上的连接IPC，配置的信息如下：  
   "type":2  
   "did":"NVR品牌:摄像头品牌:通道号" ,类似: TDWY:DAHUA:01  
   "alias":"前院", 一般用来表示摄像头所在位置，可以给用户阅读  
   "ipc_brand":"DAHUA"，IPC品牌。这个很关键，我们只能支持经过对接过的IPC  
   "nvr_brand":"TDWY",nvr品牌  
   "service_url":"192.168.1.100", 表示摄像头的地址  
   "username": IPC账号  
   "password":IPC密码  
   "audio":是否支持音频，true/false  
   "video_format":"xxx", 摄像头视频格式规范，如果不提供，系统将用默认的，如果提供，请base64编码  
   "audio_format":"xx"，IPC 音频格式规范，如果不提供，系统将用默认的。如果提供，请base64编码  
3. type=1  
   表示一个ONVIF IPC摄像头  
   "did":"uuid:xxxx",  
   "username":"",  
   "password":"",  
   "alias":"",  
   "ipc_brand":"DAHUA",  
   "auth_type":"digest" 认证方式,可能还有其他方式  
   "service_url":"", onvif 的服务地址,类似：http://192.168.150.103/onvif/device_service  
   "ptz":true/false; 是否支持云台  
   "audio":true/false; 是否支持音频  
      "video_format":"xxx", 摄像头视频格式规范，如果不提供，系统将用默认的，如果提供，请base64编码  
   "audio_format":"xx"，IPC 音频格式规范，如果不提供，系统将用默认的。如果提供，请base64编码  

### 呼叫IPC  
  1. 在intercommessage.username提供 ipc的 name。这个name在代理上线的时候会告诉终端。  
     如果是查看实时流，不再需要其他信息  
     如果是查看回放，在intercommessage.content里提供时间的参数:(json)   
      "starttime":"20190703T105010Z"  
      "endtime:":"20190703T115010Z"  
      时间格式符合ISO 8601 定义的规范。具体格式是YYYYMMDD”T”HHmmSS”Z”，可以减少用户输入的麻烦，只要用户提供初始时间，以及时长即可  
      由UI层自己计算截至时间。本可以用当前时间作为截至时间，担心IPC会拒绝。可以测试下。如果可以的话，直接用当前时间作为终止时间。  
 2. 自定义呼叫  
    不要设置intercommessage.username,但需要提供更多的信息，这里暂时用不到。

3。 