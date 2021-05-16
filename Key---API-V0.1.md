# KEY++接口文档 V0.1

## 1.密钥管理服务 /km

### 1.1.生成私钥文件

#### Request

> POST /km/genSK

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子
filename|string|no|文件名

#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 私钥文件URL
	}
    
### 1.2.生成公钥文件

#### Request

> POST /km/genPK

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子
skfile|string|yes|私钥文件URL
filename|string|no|文件名

#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 公钥文件URL
	}
    
### 1.3.生成运算密钥文件

#### Request

> POST /km/genCK

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子
filename|string|no|文件名

#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 运算密钥文件URL
	}

### 1.4.生成转换密钥文件

#### Request

> POST /km/genTK

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子
filename|string|no|文件名

#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 转换密钥文件URL
	}

### 1.5.生成镜像密钥文件

#### Request

> POST /km/genMK

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子
skfile|string|yes|私钥文件URL
filename|string|no|文件名

#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 运算镜像文件URL
	}

### 1.6.生成运算字典

#### Request

> POST /km/genDictionary

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
skfile|string|yes|私钥文件URL
ckfile|string|yes|运算密钥文件URL
filename|string|no|文件名
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 运算字典文件URL
	}

### 1.7.生成转换字典（ss: 私钥-私钥）

#### Request

> POST /km/genTransferDictSS

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
sk_out|string|yes|转出私钥文件URL
sk_in|string|yes|转入私钥文件URL
tkfile|string|yes|转换密钥文件URL
filename|string|no|文件名
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 转换字典文件URL
	}
    
### 1.8.生成实数域私钥文件

#### Request

> POST /km/genSKReal

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
seed|int|no|随机数种子
filename|string|no|文件名

#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 实数域私钥文件URL
	}

### 1.9.生成实数运算字典（含最小邻域）

#### Request

> POST /km/genDictionaryReal

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
skrealfile|string|yes|实数域私钥文件URL
filename|string|no|文件名
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 实数运算字典文件URL
	}

### 1.10.生成实数转换字典

#### Request

> POST /km/genDictionaryCompare

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
skfile|string|yes|私钥文件URL
ckfile|string|yes|运算密钥文件URL
skrealfile|string|yes|实数域私钥文件URL
filename|string|no|文件名
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": url // 实数转换字典文件URL
	}

## 2.数据加密服务 /enc

### 2.1.整数对称加密（Int32）

#### Request

> POST /enc/encInteger

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
input|int|yes|明文数据
sk|string|yes|私钥文件URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  密文base64(byte)
	}

### 2.2.整数非对称加密（Int32）

#### Request

> POST /enc/encPubInteger

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
input|int|yes|明文数据
pk|string|yes|公钥文件URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  密文base64(byte)
	}

### 2.3.长整数对称加密（Int64）

#### Request

> POST /enc/encLong

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
input|long|yes|明文数据
sk|string|yes|私钥文件URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  密文base64(byte)
	}

### 2.4.长整数非对称加密（Int64）

#### Request

> POST /enc/encPubLong

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
input|long|yes|明文数据
pk|string|yes|公钥文件URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  密文base64(byte)
	}

### 2.5.实数对称加密（Float64）

#### Request

> POST /enc/encDouble

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
input|double|yes|明文数据
sk|string|yes|私钥文件URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  密文base64(byte)
	}

### 2.6.实数非对称加密（Float64）

#### Request

> POST /enc/encPubDouble

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
input|double|yes|明文数据
pk|string|yes|公钥文件URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  密文base64(byte)
	}

### 2.7.字符串数据对称加密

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
    
### 2.8.字符串数据非对称加密

#### Request

> POST /enc/encPubString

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

### 2.9.整数数据解密（Int32）

#### Request

> POST /enc/decInteger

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

### 2.10.长整数数据解密（Int64）

#### Request

> POST /enc/decLong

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

### 2.11.实数数据解密（Float64）

#### Request

> POST /enc/decDouble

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

### 2.12.字符串数据解密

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

### 2.13.SM3编码

#### Request

> POST /enc/sm3

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
str|string|yes|编码字符串
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": hash //  Hash字符串
	}


## 3.密文运算服务 /opt

### 3.1.整型密文加法（Int32）

#### Request

> POST /opt/addInteger

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|被加数密文字符串base64(byte)
cipher2|string|yes|加数密文字符串base64(byte)
dict|string|yes|运算字典 URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  结果密文字符串
	}

### 3.2.整型密文减法（Int32）

#### Request

> POST /opt/substrateInteger

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|被减数密文字符串base64(byte)
cipher2|string|yes|减数密文字符串base64(byte)
dict|string|yes|运算字典 URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  结果密文字符串
	}
    
### 3.3.整型密文乘法（Int32）

#### Request

> POST /opt/multiplyInteger

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|被乘数密文字符串base64(byte)
cipher2|string|yes|乘数密文字符串base64(byte)
dict|string|yes|运算字典 URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  结果密文字符串
	}

### 3.4.长整型密文加法（Int64）

#### Request

> POST /opt/addLong

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|被加数密文字符串base64(byte)
cipher2|string|yes|加数密文字符串base64(byte)
dict|string|yes|运算字典 URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  结果密文字符串
	}

### 3.5.长整型密文减法（Int64）

#### Request

> POST /opt/substrateLong

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|被减数密文字符串base64(byte)
cipher2|string|yes|减数密文字符串base64(byte)
dict|string|yes|运算字典 URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  结果密文字符串
	}
    
### 3.6.长整型密文乘法（Int64）

#### Request

> POST /opt/multiplyLong

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|被乘数密文字符串base64(byte)
cipher2|string|yes|乘数密文字符串base64(byte)
dict|string|yes|运算字典 URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  结果密文字符串
	}

### 3.7.实数密文加法（Float64）

#### Request

> POST /opt/addDouble

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|被加数密文字符串base64(byte)
cipher2|string|yes|加数密文字符串base64(byte)
dict|string|yes|运算字典 URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  结果密文字符串
	}

### 3.8.实数密文减法（Float64）

#### Request

> POST /opt/substrateDouble

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|被减数密文字符串base64(byte)
cipher2|string|yes|减数密文字符串base64(byte)
dict|string|yes|运算字典 URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  结果密文字符串
	}
    
### 3.9.实数密文乘法（Float64）

#### Request

> POST /opt/multiplyDouble

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|被乘数密文字符串base64(byte)
cipher2|string|yes|乘数密文字符串base64(byte)
dict|string|yes|运算字典 URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": cipher //  结果密文字符串
	}

### 3.10.密文转换SS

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

### 3.11.密文大小比较（整数密文）

#### Request

> POST /opt/compareInteger

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|密文字符串base64(byte)
cipher2|string|yes|密文字符串base64(byte)
dictcomp|string|yes|实数转换字典 URL
dict|string|yes|运算字典 URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": int //  1: cipher1>cipher2; -1: cipher1<cipher2; 0: cipher1=cipher2
	}
    
### 3.12.密文大小比较（实数密文）

#### Request

> POST /opt/compareDouble

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|密文字符串base64(byte)
cipher2|string|yes|密文字符串base64(byte)
dict|string|yes|运算字典 URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": int //  1: cipher1>cipher2; -1: cipher1<cipher2; 0: |cipher1-cipher2|<e
	}

### 3.13.密文等值测试（字符串密文）

#### Request

> POST /opt/equalString

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
cipher1|string|yes|密文字符串1 base64(byte)
cipher2|string|yes|密文字符串2 base64(byte)
dict|string|yes|运算字典URL
trandict|string|yes|转换字典SS URL
	
#### Response
	{
	    "isSuccess": true | false,
	    "log": "",
	    "result": true | false // 密文是否相等
	}


## 4.文件获取 /

### 4.1.下载文件

> GET /getFile

#### Parameters

Name|Type|Must|Description
----|----|----|-----------
filename|string|yes|文件名

#### Response
文件内容