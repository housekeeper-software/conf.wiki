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