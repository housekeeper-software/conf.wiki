### 说明
这里配置底座的声卡工作模式，一般而言，硬件平台确定下来，这个配置则永远不会变化。所以，我们知道现在的配置就行了。

### 详解
目前的配置如下所示，这里主要描述，如果设备中有多个声卡，我们该如何选择一个合适的声卡来使用。
```
{
"playback_type":0,
"playback_value":"0",
"record_type":0,
"record_value":"0",
"record_file":"/etc/config/jxapp/tmp"
}

record_file：则用来调试，比如，我们想要知道从MIC录制的声音，就指定一个目录，则会自动保存起来。
```


