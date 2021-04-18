# DPR接口文档

## 1.密钥管理服务 /km

### 1.1.生成密钥函数部分

#### Request

> GET /km/genSKFpart

#### Parameters


Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子

#### Response
	{
	    "isSuccess": true | false,
	    "log": "",	//  出错信息
	    "result": url // 密钥函数部分文件URL
	}


### 1.2.生成密钥多项式部分

#### Request

> GET /km/genSKZpart

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子
hashstr|string|yes|用于身份认证的字符串Hash

#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 密钥多项式部分文件URL
	}


### 1.3.拼装完整私钥文件

#### Request

> GET /km/composeSK

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
fpart|string|yes|函数部分文件URL
zpart|string|yes|多项式部分文件URL

#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 私钥文件URL
	}


### 1.4.生成私钥文件

#### Request

> GET /km/genSK

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子

#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 私钥文件URL
	}


### 1.5.生成公钥文件

#### Request

> GET /km/genPK

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子
sk|string|yes|私钥文件URL

#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 公钥文件URL
	}


### 1.6.生成镜像密钥

#### Request

> GET /km/genMK

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子
sk|string|yes|私钥文件URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 镜像密钥文件URL
	}


### 1.7.生成运算密钥

#### Request

> GET /km/genCK

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 运算密钥文件URL
	}


### 1.8.生成运算字典

#### Request

> GET /km/genDictionary

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
sk|string|yes|私钥文件URL
ck|string|yes|运算密钥URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 运算字典文件URL
	}


### 1.9.生成转换密钥

#### Request

> GET /km/genTK

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 转换密钥文件URL
	}


### 1.10.生成转换字典（ss: 私钥-私钥）

#### Request

> GET /km/genTransferDictSS

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
sk_out|string|yes|转出私钥文件URL
sk_in|string|yes|转入私钥文件URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 转换字典文件URL
	}

### 1.11.生成转换字典（sp: 私钥-公钥）

#### Request

> GET /km/genTransferDictSP

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
sk_out|string|yes|转出私钥文件URL
pk_in|string|yes|转入公钥文件URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 转换字典文件URL
	}
    

## 2.数据加密服务 /enc

### 2.1.字符串数据对称加密

#### Request

> POST /enc/encString

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
message|string|yes|明文字符串
sk|string|yes|私钥文件URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  密文base64(byte)
	}

### 2.2.字符串数据非对称加密

#### Request

> POST /enc/encAsyncString

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
message|string|yes|明文字符串
pk|string|yes|公钥文件URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  密文base64(byte)
	}


### 2.3.字符串数据解密

#### Request

> POST /enc/decString

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher|string|yes|密文字符串base64(byte)
sk|string|yes|私钥文件URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": message //  明文字符串
	}


## 3.密文运算服务 /opt

### 3.1.密文转换SS

#### Request

> POST /opt/tranSS

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher|string|yes|源密文字符串base64(byte)
trandict|string|yes|转换字典SS URL
dict|string|yes|运算字典 URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  目标密文字符串
	}


### 3.2.密文转换SP

#### Request

> POST /opt/tranSP

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher|string|yes|源密文字符串base64(byte)
trandict|string|yes|转换字典SP URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher // 目标密文字符串
	}


### 3.3.密文等值测试

#### Request

> POST /opt/equalString

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|密文字符串1 base64(byte)
cipher2|string|yes|密文字符串2 base64(byte)
dict|string|yes|运算字典URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": true | false // 密文是否相等
	}
