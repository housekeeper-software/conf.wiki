# 影子描述文件格式  
~~~
格式说明:  
 "name":"conf", //该配置的名称
 "version":"", //该项配置的版本，一般只对app中的某些项有效，比如app的版本
 "hash":"xx", //该项文件的md5
 "filename":"server.json", //该项配置的文件名
 "url":"" //该项文件的下载地址，可以全路径/或者相对路径

{
   "timestamp":"xxxxx",
   "conf":[
      {
         "name":"conf",
         "version":"",
         "hash":"xx",
         "filename":"server.json",
         "url":""
      }
   ],
   "user":[
      {
         "name":"resident",
         "version":"",
         "hash":"xx",
         "filename":"redident.json",
         "url":""
      },
      {
         "name":"guest",
         "version":"",
         "hash":"xx",
         "filename":"guest.json",
         "url":""
      }
   ],
   "iptable":[
      {
         "name":"iptable",
         "version":"",
         "hash":"xx",
         "filename":"iptable.json",
         "url":""
      }
   ],
   "app":{
      "rv1109":[
         {
            "name":"app",
            "version":"",
            "hash":"xx",
            "filename":"app.tar.gz",
            "url":""
         },
         {
            "name":"script",
            "version":"",
            "hash":"xx",
            "filename":"update.sh",
            "url":""
         },
         {
            "name":"lib",
            "version":"",
            "hash":"xx",
            "filename":"lib.tar.gz",
            "url":""
         }
      ],
      "rk3288":[
         {
            "name":"app",
            "version":"",
            "hash":"xx",
            "filename":"app.apk",
            "url":""
         }
      ]
   }
}
~~~

# 用户影子描述文件
~~~
{
  "0010011212": [  //单元 parentcode
    {
      "userd": "12001212",  //用户id
      "hash": "579f848e4e3087afdaf82dcdaf0b2f6c" //用户摘要(可以用时间戳，或者除了自增主键之外的其他项连接起来hash，在对用户操作的时候产生，可以直接保存到用户表中)
    },
    {
      "userd": "12001213",
      "hash": "579f848e5e3087afdaf82dcdaf0b2f6c"
    }
  ],
  "0010011213": [
    {
      "userd": "12001212",
      "hash": "579f848e4e3087afdaf82dcdaf0b2f6c"
    },
    {
      "userd": "12001213",
      "hash": "579f848e5e3087afdaf82dcdaf0b2f6c"
    }
  ],
  "shared": [
    {
      "userd": "12001212",
      "hash": "579f848e4e3087afdaf82dcdaf0b2f6c"
    },
    {
      "userd": "12001213",
      "hash": "579f848e5e3087afdaf82dcdaf0b2f6c"
    }
  ]
}
~~~

# GetUser返回  
~~~
{
  "code": "200",
  "content": [
    {
      "deviceNumber": "xx", //该用户关联的室内机编号
      "parentCode": "xx", //改用关联的单元号
      "userId": "xx", //用户id，社区唯一
      "hash": "xxx", //用户摘要，设备端用来比对用户信息是否发生改变的依据
      "userName": "xxx", //用户名
      "faceFeature": "base64", //人脸特征，md5
      "personType": "residents", //用户类型
      "imageUrl": "xxx", //用户照片下载地址，全路径
      "imageHash": "", //用户照片文件的md5
      "cardNumber": "", //用户卡的号码（可选)
      "idNumber": "", //用户身份证（可选）
      "fingerFeature": "base64", //用户指纹（可选）
      "familyPassword": "md5", //用户进入密码（整个家庭只有一个）
      "coercePassword": "md5", //挟持密码（每个家庭可允许一个），记住，密码传输的都是md5，也就密码只能重置
      "startTime": 0, //该用户生效时间
      "endTime": 0 //该用户截至时间，=0，表示永不过期
    },
    {
      "deviceNumber": "xx",
      "parentCode": "xx",
      "userId": "xx",
      "hash": "xxx",
      "userName": "xxx",
      "faceFeature": "base64",
      "personType": "residents",
      "imageUrl": "xxx",
      "imageHash": "",
      "cardNumber": "",
      "idNumber": "",
      "fingerFeature": "base64",
      "familyPassword": "md5",
      "coercePassword": "md5",
      "startTime": 0,
      "endTime": 0
    }
  ]
}
~~~

# 设备配置  
~~~
{
   "destroyAlarm":true, 
   "illegalOpenAlarm":true,
   "doorOpenAlarmDelay":30,
   "doorOpenAlarmDuration":60,
   "bodyTemperatureThreshold":37.5,
   "screenOffDelay":120,
   "videoRecordDuration":10,
   "videoRecordWithAudio":false,
   "maxRingTime":60,
   "maxConnectTime":120,
   "openDoorCharacter":"*#",
   "sharedPassword":"",
   "callCenterMode":1,
   "callDeviceMode":1,
   "maxCallPhone":2,
   "maxMonitorSession":6,
   "inputMask":[
      {
         "type":10,  //梯口机
         "mask":"0,0,0,2,2"
      },
      {
         "type":11, //围墙机
         "mask":"2,3,2,2,2"
      },
      {
         "type":12, //别墅门口机
         "mask":"0,0,0,0,2"
      },
      {
         "type":13, //中心管理机
         "mask":"2,3,2,2,2"
      }
   ],
   "intercom":{
      "enable":true, //是否使能对讲功能
      "proxy":"127.0.0.1:5060",
      "port":5060,
      "prefix":""
   },
   "voip":{
      "enable":true, //是否使能电话呼叫功能
      "proxy":"47.102.133.67:5060",
      "prefix":"1112"
   }
}
~~~
# 协议中的数据结构
~~~
下述结构是Go语言的结构，json字段名看 ``中的定义

type Login struct {
	Cmd             string `json:"cmd"`
	Ack             bool   `json:"ack"`
	DeviceId        string `json:"deviceId"`
	Model           string `json:"model"`
	Platform        string `json:"platform"`
	Vendor          string `json:"vendor"`
	FaceEngine      string `json:"faceEngine"`
	ShadowTimestamp string `json:"shadowTimestamp"`
}
type LoginAck struct {
	Cmd            string `json:"cmd"`
	Ack            bool   `json:"ack"`
	Code           string `json:"code"`
	Token          string `json:"token"`
	DeviceNumber   string `json:"deviceNumber"`
	CommunityId    string `json:"communityId"`
	WebServiceUrl  string `json:"webServiceUrl"`
	VoipUserId     string `json:"voipUserId"`
	VoipPassword   string `json:"voipPassword"`
	ServerTime     int64  `json:"serverTime"`
	KaInterval     int    `json:"kaInterval"`
	ShadowInterval int    `json:"shadowInterval"`
}

type KeepAlive struct {
	Cmd        string `json:"cmd"`
	Ack        bool   `json:"ack"`
	DeviceId   string `json:"deviceId"`
	DeviceTime int64  `json:"deviceTime"`
	Index      int    `json:"index"`
	Param      struct {
		DeviceTemperature int    `json:"deviceTemperature"`
		MemoryUsage       string `json:"memoryUsage"`
		DiskUsage         string `json:"diskUsage"`
	}
}

type KeepAliveAck struct {
	Cmd string `json:"cmd"`
	Ack bool   `json:"ack"`
	ShadowTimestamp string `json:"shadowTimestamp"`
}

type ShadowSync struct {
	Cmd             string `json:"cmd"`
	Ack             bool   `json:"ack"`
	ShadowTimestamp string `json:"shadowTimestamp"`
}

type ShadowSyncAck struct {
	Cmd             string `json:"cmd"`
	Ack             bool   `json:"ack"`
	DeviceId        string `json:"deviceId"`
	ShadowTimestamp string `json:"shadowTimestamp"`
}

type DeviceAlert struct {
	Cmd      string `json:"cmd"`
	Ack      bool   `json:"ack"`
	DeviceId string `json:"deviceId"`
	UserId   string `json:"userId"`
	Type     int    `json:"type"`
	Content  string `json:"content"`
	Time     int64  `json:"time"`
	Photo    string `json:"photo"`
}

type CancelWarning struct {
	Cmd  string `json:"cmd"`
	Ack  bool   `json:"ack"`
	Type int    `json:"type"`
}

type Control struct {
	Cmd  string `json:"cmd"`
	Ack  bool   `json:"ack"`
	Type string `json:"type"`
}

type ControlAck struct {
	Cmd      string `json:"cmd"`
	Ack      bool   `json:"ack"`
	DeviceId string `json:"deviceId"`
	Type     string `json:"type"`
}

type OpenDoor struct {
	Cmd        string `json:"cmd"`
	Ack        bool   `json:"ack"`
	Type       string `json:"type"`
	UserId     string `json:"userId"`
	UserName   string `json:"userName"`
	DeviceName string `json:"deviceName"`
}

type OpenDoorAlert struct {
	Cmd          string `json:"cmd"`
	Ack          bool   `json:"ack"`
	DeviceId     string `json:"deviceId"`
	UserId       string `json:"userId"`
	DeviceNumber string `json:"deviceNumber"`
	CallId       string `json:"callId"`
	AccessTime   int64  `json:"accessTime"`
	AccessWay    int    `json:"accessWay"`
	Direction    int    `json:"direction"`
	AccessResult bool   `json:"accessResult"`
	Photo        string `json:"photo"`
	Video        string `json:"video"`
}

type CallbackPush struct {
	Cmd          string `json:"cmd"`
	Ack          bool   `json:"ack"`
	State        int    `json:"state"`
	DeviceId     string `json:"deviceId"`
	DeviceNumber string `json:"deviceNumber"`
	CalleeNumber string `json:"calleeNumber"`
	CallId       string `json:"callId"`
	CallTime     int64  `json:"callTime"`
	Photo        string `json:"photo"`
}

type CallStatePush struct {
	Cmd             string `json:"cmd"`
	Ack             bool   `json:"ack"`
	DeviceId        string `json:"deviceId"`
	DeviceNumber    string `json:"deviceNumber"`
	SubDeviceNumber string `json:"subDeviceNumber"`
	CallId          string `json:"callId"`
	CallTime        int64  `json:"callTime"`
	CallPhoneNumber string `json:"callPhoneNumber"`
	CallState       int    `json:"callState"`
	CallResult      int    `json:"callResult"`
	Photo           string `json:"photo"`
}

type RequestShadow struct {
	DeviceNumber string `json:"deviceNumber"`
	Platform     string `json:"platform"`
	Model        string `json:"model"`
	Vendor       string `json:"vendor"`
	Token        string `json:"token"`
}
~~~