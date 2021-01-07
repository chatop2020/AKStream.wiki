#AKStreamKeeper类接口
 - A. GuessAnRtpPort 猜一个可用的Rtp端口
 - 接口地址-http://ip:port​/AKStreamKeeper​/GuessAnRtpPort
 - 请求方法-HttpGet
 - 是否需要鉴权认证-是
 - 请求参数
 
 | 名称            | 类型     | 是否可空 | 说明       |
|---------------|--------|------|----------|
| mediaServerId | String | 否    | 流媒体服务器ID |
| min | ushort | 否    | 最小端口（留空或填0，从端口范围内找一个） |
| max | ushort | 否    | 最大端口（留空或填0，从端口范围内找一个） |

- 返回参数

  类型     | 是否可空 | 说明       |
|---------------|--------|------|----------|
|  ushort | 否    | 猜到的可用端口号（返回为0时失败） |

> - 2. DeleteFile 删除一个指定文件
> - 接口地址-http://ip:port​/AKStreamKeeper​/DeleteFile
> - 请求方法-HttpGet
> - 是否需要鉴权认证-是
> - 请求参数

 | 名称            | 类型     | 是否可空 | 说明       |
|---------------|--------|------|----------|
| mediaServerId | String | 否    | 流媒体服务器ID |
| filePath | string | 否    | 文件路径 |


- 返回参数

  类型     | 是否可空 | 说明       |
|---------------|--------|------|----------|
|  bool | 否    | true/flase(成功/失败) |
 
 
- 3. KeeperHealth 获取流媒体治理程序健康状态
- 接口地址-http://ip:port​/AKStreamKeeper​/KeeperHealth
- 请求方法-HttpGet
- 是否需要鉴权认证-是
- 请求参数

 | 名称            | 类型     | 是否可空 | 说明       |
|---------------|--------|------|----------|
| mediaServerId | String | 否    | 流媒体服务器ID |

- 返回参数

  类型     | 是否可空 | 说明       |
|---------------|--------|------|----------|
|  bool | 否    | true/flase(成功/失败) |