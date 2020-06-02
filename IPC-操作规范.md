### 摄像头分类
1. type=0    
   表示是一个独立的IPC，配置的时候需要提供如下信息：  
   "type":0  
   "did":"IPC:摄像头品牌:ip" ,类似: IPC:DAHUA:192.168.1.100  
   "alias":"前院", 一般用来表示摄像头所在位置，可以给用户阅读  
   "brand":"DAHUA"，IPC品牌。这个很关键，我们只能支持经过对接过的IPC    
   "service_url":"192.168.1.100[:port]", 表示摄像头的IP地址，此处可以设置端口，也可以不设置，就是说如果用户明确知道该品牌的默认端口被修改，这里就需要设置。  
   "channel":"1",表示摄像头通道号，字符串请注意。默认从1开始      
   "username": IPC账号   
   "password":IPC密码  
   "audio":true/false ： 是否支持音频  
   "ptz":true/false ：是否支持云台  
2. type=2  
   表示是NVR上的连接IPC，配置的信息如下：  
   "type":2  
   "did":"唯一标识" ,可以这么创建："NVR:DAHUA:192.168.1.100:1 表示:NVR:品牌:IP地址:通道号，这样可以唯一决定一个IPC   
   "alias":"前院", 一般用来表示摄像头所在位置，可以给用户阅读，如果用户不提供，可以写“通道xx”或者 channel xx（英文版）     
   "brand":"DAHUA"，IPC品牌。这个很关键，我们只能支持经过对接过的IPC    
   "service_url":"192.168.1.100[:port]", 表示摄像头的IP地址，端口可选     
   "channel":"1",表示摄像头通道号，字符串请注意。UI表现上可以允许用户一次勾选所有使用的端口     
   "username": IPC账号   
   "password":IPC密码  
   "audio":true/false ： 是否支持音频  
   "ptz":true/false ：是否支持云台    
3. type=1  
   表示一个ONVIF IPC摄像头  
   "did":"ONVIF:uuid:xxxx",  
   "username":"",  
   "password":"",  
   "alias":"",  
   "brand":"DAHUA",  
   "auth_type":"digest" 认证方式,有很多种方式，这个可以放在云端配置中，没有必要让用户选择。    
   "service_url":"", onvif 的服务地址,类似：http://192.168.150.103/onvif/device_service,这个地方是使用onvif discovery找出来的地址    
   "ptz":true/false; 是否支持云台   
   "audio":true/false ,是否支持声音  

### 呼叫IPC  
  1. 在intercommessage.username提供 ipc的 name。这个name在代理上线的时候会告诉终端。  
     如果是查看实时流，不再需要其他信息  
     如果是查看回放，在intercommessage.content里提供时间的参数:(json)   
      "starttime":"20190703T105010Z"  
      "endtime:":"20190703T115010Z"  
      "stream_type":0/1/2  
      在play的时候要指定视频的品质。0：代表超清，1：高清，2：普清  
      规则是：如果是Internet路由，则默认选择1， 如果是本地路由，选择0；如果用户感觉到视频很卡，可以重新用2进行play。  
      当然，普通不一定存在，可能会返回失败。

      时间格式符合ISO 8601 定义的规范。具体格式是YYYYMMDD”T”HHmmSS”Z”，可以减少用户输入的麻烦，只要用户提供初始时间，以及时长即可  
      由UI层自己计算截至时间。本可以用当前时间作为截至时间，担心IPC会拒绝。可以测试下。如果可以的话，直接用当前时间作为终止时间。  
 2. 自定义呼叫  
    不要设置intercommessage.username,但需要提供更多的信息，这里暂时用不到。

 3.ONVIF  
   只有一体机支持，只需要设置username即可。回放同上所述

### 代理对IPC的处理逻辑  
  代理本身无法处理现在和未来的IPC类型，而是通过lua脚本来解析IPC的品牌和IP参数，以及其他一些请求参数，来最终生成RTSP 的url和range参数。
  代理在正式请求IPC之前，按如下逻辑操作：
  （1）检查代理 conf/rtsp目录下有没有这个品牌的lua脚本，比如DAHUA,则请求conf/rtsp/DAHUA.lua，如果此文件存在，加载并得到最终的IPC地址和参数。
  （2）如果本地没有，则通过conf/rtsp.ini中的url地址向服务器请求，并缓存到本地

### 云台控制
  之前只有ONVIF支持云台控制，但是在NVR、或者RTSP模式下，某些品牌可以通过HTTP API实现云台控制，比如大华IPC。  
  但控制的协议可能和ONVIF标准完全不同，但是，对于UI层只需要使用ONVIF的ptz command即可。  
  我们在代理中通过lua脚本实现协议转换，并最终形成http API参数进行请求。

### 解析
  首先，我们要明确一点，我们能够添加到系统中的IPC一定是我们支持的，不支持的不能添加进来，因为不知道怎么操作。

  type = 0(RTSP), 2(NVR)的区别和联系。  
  type = 0;也就是我们在平板上添加了一个独立的IPC，并没有连接到NVR。这种场景是存在的。
  首先，我们要给这个设备一个系统中唯一的名字，如前所述，可以用 IPC:品牌:IP组合成一个唯一的名字。这个名字对上层来说，比如手机端应该可以解读出特定的类型含义来。以便于我们更好的理解。但是显示给用户的名字是alias。
  因为是我们所支持的IPC类型，所以上层需要提供的信息就比较少了。
  service_url:只提供ip地址即可。
  username和password必须要提供。channel默认为1即可。是否支持PTZ，这个应该从后台获取品牌列表的时候就决定了。
  是否支持音频，这个由用户来决定。就看设备有没有连接音频设备。
  

   type = 2，表示IPC连接到NVR上。比如大华的，天地伟业的。
   提供的参数如同type=0;  
   唯一需要注意的是 did=NVR:品牌:NVRIP地址:通道号，这样可以唯一标识一个IPC。  
    
    type=1 标识支持ONVIF协议的独立IPC。did=ONVIF:uuid:XXXXX
    

### 快进和后退  
   此功能仅限于回放的时候才可能有效。  具体做法：
   sendconfigure(intercommessage)  
   content中打包json  
   "cmd":"seek"
    "ntp":"ntp=0000-"  
  
  在上层收到 ringing消息的IntercomMessage.content包含一段json  
   ~~~
{"npt":"npt=0.000000-1054.000000"}  
   ~~~  
   前面一个串表示当前播放相对于起始时间的偏移， 后面一个是结束时间的偏移。  
   一般，前面一个时间都是0，表示从指定时间的头开始播放，后面就是整个视频的长度，可以当作进度条的总长  
   

### lua脚本  
  我们在conf/rtsp目录下放置所有支持品牌的脚本。脚本的名字和brand的名字一致（严格匹配大小写）  
  每个lua脚本实现两个函数：
  play,ptz
  均没有参数。C++层提供两个函数方法可以给LUA调用：
  c_getdeviceparam：用来获取设备信息
  ~~~
  local ret = c_getparam();
  var type = ret["type];
  var router = ret["router"];
  var did = ret["did"];
  var service_url= ret["service_url"];
  var channel = ret["channel"] --这里是字符串
  var brand=ret["brand"];
  ~~~
  lua脚本要判断router,以便根据场景给不同的流，比如是云端过来的，则给辅流，本地过来的给主流，流的分辨率不同。  
  c_setresult：用来设置执行结果。依次返回4个参数即可
  ~~~
  bool result, //表示成功失败
  string request_url,  //rtsp请求地址
  string stream_url, //rtsp流地址，大多数情况下和request_url一致
  string range ： //回放的时候才需要提供，或者不提供
  ~~~
  
  关于play的实现：   
  lua call c_getplayparam，获得：
  table["starttime"], table["endtime"],
  如果参数中有 starttime,endtime就是回放，这时候需要注意回放的地址和range的设置  
  如果没有上述参数，就是正常播放。 从lua中返回的地址就是真实的请求地址，C++只会在url后面增加tackid而已，其他的不做改动。  
  
  关于ptz：  
  某些NVR可以提供HTTPAPI 实现ptz控制。比如大华的：
  http://<ip>/cgi-bin/ptz.cgi?action=[action]&channel=[ch]&code=[code]&arg1=[argstr]& arg2=[argstr]&arg3=[argstr]
  ptz参数最多有4个：
  table["action"]:表示动作
  table["pan"]: 问卞俊杰
  table["tilt"]:问卞俊杰
  table["zoom"]: 表示镜头伸缩  
  action：  
  enum PTZAction {
  PTZ_Action_Continous_Move,
  PTZ_Action_Absolute_Move,
  PTZ_Action_Stop,
  PTZ_Action_Goto_Home,
  PTZ_Action_Set_Home_Position,
  PTZ_ACTION_MAX
};


### 从服务器获取脚本  
   为了方便后续扩展，代理本身允许从服务器下载新的lua脚本，以便支持更多的设备品牌。   
   如果不支持外网的社区不要配置，免得请求不到耗费很多时间。
   url配置在 conf/rtsp.ini
  [conf]
  url=http://transit.house-keeper.cn/xxxxxx
  用get方式请求，类似这样： http://xxx/xxx?brand=DAHUA
  返回一个lua脚本内容，代理直接保存到文件中。