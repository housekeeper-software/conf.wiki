# 影子描述文件格式  
~~~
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
  "0010011212": [
    {
      "userd": "12001212",
      "hash": "579f848e4e3087afdaf82dcdaf0b2f6c"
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
         "type":10,
         "mask":"0,0,0,2,2"
      },
      {
         "type":11,
         "mask":"2,3,2,2,2"
      },
      {
         "type":12,
         "mask":"0,0,0,0,2"
      },
      {
         "type":13,
         "mask":"2,3,2,2,2"
      }
   ],
   "intercom":{
      "enable":true,
      "proxy":"127.0.0.1:5060",
      "port":5060,
      "prefix":""
   },
   "voip":{
      "enable":true,
      "proxy":"47.102.133.67:5060",
      "prefix":"1112"
   }
}
~~~