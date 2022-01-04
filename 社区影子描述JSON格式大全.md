# 影子描述文件格式  
~~~
格式说明:
 "scheme": "conf",
 "model": "", //mode=""表示兼容所有平台，否则支持多个，用逗号分隔，如 rv1109,rk3288  
 "name":"conf", //该配置的名称
 "version":"", //该项配置的版本，一般只对app中的某些项有效，比如app的版本
 "hash":"xx", //该项文件的md5
 "filename":"server.json", //该项配置的文件名
 "url":"" //该项文件的下载地址，可以全路径/或者相对路径

{
	"timestamp": "1011",
	"content": [
		{
			"scheme": "conf",
			"model": "",
			"name": "server",
			"version": "",
			"hash": "97510cbef8f8da4bcce0cd1ce703b532",
			"filename": "server.json",
			"url": "/intercom/download?file=server.json"
		},
		{
			"scheme": "conf",
			"model": "",
			"name": "intercom",
			"version": "",
			"hash": "4bb04806cb1aba105ae3e670bf775307",
			"filename": "intercom.json",
			"url": "/intercom/download?file=intercom.json"
		},
		{
			"scheme": "user",
			"model": "",
			"name": "resident",
			"version": "",
			"hash": "f33001be5c35c3ac724d977b3300b69f",
			"filename": "resident.json",
			"url": "/intercom/download?file=resident.json"
		},
		{
			"scheme": "user",
			"model": "",
			"name": "guest",
			"version": "",
			"hash": "7ba03a982d6a860066eb18828394ba1c",
			"filename": "guest.json",
			"url": "/intercom/download?file=guest.json"
		},
		{
			"scheme": "iptable",
			"model": "",
			"name": "iptable",
			"version": "",
			"hash": "4250d5c7a7d7b3a790d7906f0c662385",
			"filename": "iptable.json",
			"url": "/intercom/download?file=iptable.json"
		},
		{
			"scheme": "app",
			"model": "rv1109",
			"name": "app",
			"version": "",
			"hash": "d8c3836611bdd89317f35297d86dc1ff",
			"filename": "app.tar.gz",
			"url": "/intercom/download?file=app.tar.gz"
		},
		{
			"scheme": "app",
			"model": "rk3288",
			"name": "app",
			"version": "",
			"hash": "d8c3836611bdd89317f35297d86dc1ff",
			"filename": "app.tar.gz",
			"url": "/intercom/download?file=app.tar.gz"
		}
	]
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
      "parentCode": "xx", //所述房号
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
  "destroyAlarm": true,
  "illegalOpenAlarm": true,
  "doorOpenAlarmDelay": 30,
  "doorOpenAlarmDuration": 60,
  "bodyTemperatureThreshold": 37.5,
  "screenOffDelay": 120,
  "videoRecordDuration": 10,
  "videoRecordWithAudio": false,
  "sharedPassword": "e10adc3949ba59abbe56e057f20f883e",
}
~~~

# 对讲配置
~~~
{
  "maxMonitorTime": 60,
  "openDoorDTMF": "*#",
  "openDoorCmd": "open door",
  "sessionKey": "session",
  "maxCallPhone": 2,
  "maxMonitorSession": 6,
  "centerPhone": [
    "189XXXXX302",
    "136XXXXX280"
  ],
  "deviceSequence": [
    {
      "router": "p2p",
      "delay": 0,
      "maxRingTime": 30,
      "maxConnectTime": 120
    },
    {
      "router": "telephone",
      "delay": 30,
      "maxRingTime": 45,
      "maxConnectTime": 120
    }
  ],
  "centerSequence": [
    {
      "router": "p2p",
      "delay": 0,
      "maxRingTime": 30,
      "maxConnectTime": 120
    },
    {
      "router": "telephone",
      "delay": 30,
      "maxRingTime": 45,
      "maxConnectTime": 120
    }
  ],
  "router": [
    {
      "name": "auto",
      "port": 5080,
      "type": 0,
      "proxy": "",
      "stun": "",
      "prefix": ""
    },
    {
      "name": "p2p",
      "port": 5060,
      "type": 1,
      "proxy": "",
      "stun": "",
      "prefix": ""
    },
    {
      "name": "server",
      "port": 0,
      "type": 2,
      "proxy": "127.0.0.1:5060",
      "stun": "",
      "prefix": ""
    },
    {
      "name": "cloud",
      "port": 0,
      "type": 3,
      "proxy": "127.0.0.1:5060",
      "stun": "",
      "prefix": ""
    },
    {
      "name": "telephone",
      "port": 0,
      "type": 4,
      "proxy": "47.102.133.67:5060",
      "stun": "",
      "prefix": "1112"
    }
  ]
}
~~~
# 房号表
~~~
{
  "version": "101",
  "buildTime": "2012/12/12 12:12:12",
  "communityName": "万国城",
  "fullAddress": "北京北京市昌平区111",
  "inputMask": [
    {
      "type": 10,
      "mask": "0,0,0,2,2"
    },
    {
      "type": 11,
      "mask": "2,3,2,2,2"
    },
    {
      "type": 12,
      "mask": "0,0,0,0,2"
    },
    {
      "type": 13,
      "mask": "2,3,2,2,2"
    }
  ],
  "devices": [
    {
      "alias": "1期3栋1单元1层单元门口机1",
      "code": "010030100101",
      "gateway": "192.168.16.1",
      "ip": "192.168.16.125",
      "mask": "255.255.255.0",
      "parentCode": "0100301001",
      "type": 10
    },
    {
      "alias": "1期3栋1单元1层单元门口机2",
      "code": "010030100102",
      "gateway": "192.168.248.1",
      "ip": "192.168.250.11",
      "mask": "255.255.248.0",
      "parentCode": "0100301001",
      "type": 10
    },
    {
      "alias": "1期3栋1单元1层1室分体机1",
      "code": "01003010010101",
      "gateway": "192.168.16.1",
      "ip": "192.168.16.2",
      "mask": "255.255.255.0",
      "parentCode": "010030100101",
      "type": 14
    },
    {
      "alias": "1期3栋1单元1层1室分体机2",
      "code": "01003010010102",
      "gateway": "192.168.248.1",
      "ip": "192.168.250.15",
      "mask": "255.255.248.0",
      "parentCode": "010030100101",
      "type": 14
    },
    {
      "alias": " 1期1栋2单元1层别墅门口机1",
      "code": "010010200101",
      "gateway": "192.168.248.1",
      "ip": "192.168.250.15",
      "mask": "255.255.248.0",
      "parentCode": "0100102001",
      "type": 12
    },
    {
      "alias": " 1期1栋2单元1层别墅门口机2",
      "code": "010010200102",
      "gateway": "192.168.248.1",
      "ip": "192.168.250.15",
      "mask": "255.255.248.0",
      "parentCode": "0100102001",
      "type": 12
    },
    {
      "alias": "管理中心1",
      "code": "0001",
      "gateway": "192.168.248.1",
      "ip": "192.168.250.15",
      "mask": "255.255.248.0",
      "parentCode": "00",
      "type": 13
    },
    {
      "alias": "管理中心2",
      "code": "0002",
      "gateway": "192.168.248.1",
      "ip": "192.168.250.15",
      "mask": "255.255.248.0",
      "parentCode": "00",
      "type": 13
    },
    {
      "alias": "围墙机3",
      "code": "0003",
      "gateway": "192.168.248.1",
      "ip": "192.168.250.15",
      "mask": "255.255.248.0",
      "parentCode": "00",
      "type": 11
    },
    {
      "alias": "围墙机4",
      "code": "0004",
      "gateway": "192.168.248.1",
      "ip": "192.168.250.15",
      "mask": "255.255.248.0",
      "parentCode": "00",
      "type": 11
    }
  ]
}
~~~
# 协议中的数据结构
~~~
下述结构是Go语言的结构，json字段名看 ``中的定义
package server

//设备登录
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

type Account struct {
	Router   string `json:"router"`
	UserId   string `json:"userId"`
	Password string `json:"password"`
}

//服务器登录返回
type LoginAck struct {
	Cmd           string    `json:"cmd"`
	Ack           bool      `json:"ack"`
	Code          string    `json:"code"`
	Token         string    `json:"token"`
	DeviceNumber  string    `json:"deviceNumber"`
	CommunityId   string    `json:"communityId"`
	WebServiceUrl string    `json:"webServiceUrl"`
	ServerTime    int64     `json:"serverTime"`
	KaInterval    int       `json:"kaInterval"`  //毫秒单位
	Account       []Account `json:"account"`
}

//设备发送心跳包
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
	} `json:"param"`
}

//服务器回复心跳包
type KeepAliveAck struct {
	Cmd             string `json:"cmd"`
	Ack             bool   `json:"ack"`
	ShadowTimestamp string `json:"shadowTimestamp"`
}

//服务器通知设备同步shadow
type ShadowSync struct {
	Cmd             string `json:"cmd"`
	Ack             bool   `json:"ack"`
	ShadowTimestamp string `json:"shadowTimestamp"`
}

//设备同步shadow完成之后向服务器报告
type ShadowSyncAck struct {
	Cmd             string `json:"cmd"`
	Ack             bool   `json:"ack"`
	DeviceId        string `json:"deviceId"`
	ShadowTimestamp string `json:"shadowTimestamp"`
}

//设备报警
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

//服务器通知设备取消报警
type CancelWarning struct {
	Cmd  string `json:"cmd"`
	Ack  bool   `json:"ack"`
	Type int    `json:"type"`
}

//服务器发送控制命令
type Control struct {
	Cmd  string `json:"cmd"`
	Ack  bool   `json:"ack"`
	Type string `json:"type"`
}

//设备发送控制命令回复
type ControlAck struct {
	Cmd      string `json:"cmd"`
	Ack      bool   `json:"ack"`
	DeviceId string `json:"deviceId"`
	Type     string `json:"type"`
}

//平台推送开门指令
type OpenDoor struct {
	Cmd        string `json:"cmd"`
	Ack        bool   `json:"ack"`
	Type       string `json:"type"`
	UserId     string `json:"userId"`
	UserName   string `json:"userName"`
	ParentCode string `json:"parentCode"`
}

//设备上报开门通知
type OpenDoorAlert struct {
	Cmd          string `json:"cmd"`
	Ack          bool   `json:"ack"`
	DeviceId     string `json:"deviceId"`
	UserId       string `json:"userId"`
	ParentCode   string `json:"parentCode"`
	CallId       string `json:"callId"`
	AccessTime   int64  `json:"accessTime"`
	AccessWay    int    `json:"accessWay"`
	Direction    int    `json:"direction"`
	AccessResult bool   `json:"accessResult"`
	Photo        string `json:"photo"`
	Video        string `json:"video"`
}

//呼叫推送
type CallbackPush struct {
	Cmd          string `json:"cmd"`
	Ack          bool   `json:"ack"`
	State        int    `json:"state"`
	DeviceId     string `json:"deviceId"`
	ParentCode   string `json:"parentCode"`
	CalleeNumber string `json:"calleeNumber"`
	CallId       string `json:"callId"`
	CallTime     int64  `json:"callTime"`
	Photo        string `json:"photo"`
}

//呼叫状态
type CallStatePush struct {
	Cmd             string `json:"cmd"`
	Ack             bool   `json:"ack"`
	DeviceId        string `json:"deviceId"`
	ParentCode      string `json:"parentCode"`
	DeviceNumber    string `json:"deviceNumber"`
	CallId          string `json:"callId"`
	CallTime        int64  `json:"callTime"`
	CallPhoneNumber string `json:"callPhoneNumber"`
	CallState       int    `json:"callState"`
	CallResult      int    `json:"callResult"`
	Photo           string `json:"photo"`
}

//设备通过webservice 请求shadow
type RequestShadow struct {
	DeviceNumber string `json:"deviceNumber"`
	Platform     string `json:"platform"`
	Model        string `json:"model"`
	Vendor       string `json:"vendor"`
	Token        string `json:"token"`
}

//设备通过webservice请求用户
type RequestUser struct {
	DeviceNumber string   `json:"deviceNumber"`
	Platform     string   `json:"platform"`
	Model        string   `json:"model"`
	Vendor       string   `json:"vendor"`
	Token        string   `json:"token"`
	Users        []string `json:"userId"`
}

//用户信息
type UserInfo struct {
	ParentCode      string `json:"parentCode"`
	UserId          string `json:"userId"`
	Hash            string `json:"hash"`
	UserName        string `json:"userName"`
	UserType        int    `json:"userType"`
	PhoneNumber     string `json:"phoneNumber"`
	EnablePhoneCall bool   `json:"enablePhoneCall"`
	FaceFeature     string `json:"faceFeature"`
	ImageUrl        string `json:"imageUrl"`
	ImageHash       string `json:"imageHash"`
	CardNumber      string `json:"cardNumber"`
	IdNumber        string `json:"idNumber"`
	FingerFeature   string `json:"fingerFeature"`
	FamilyPassword  string `json:"familyPassword"`
	CoercePassword  string `json:"coercePassword"`
	StartTime       int64  `json:"startTime"`
	EndTime         int64  `json:"endTime"`
}

//服务器返回用户集合
type RequestUserAck struct {
	Code    string     `json:"code"`
	Content []UserInfo `json:"content"`
}

~~~