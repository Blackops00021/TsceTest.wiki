# CityExpress用户端APP接口文档
## `该文档仅供内部人员交流使用，未经许可禁止对外传播`
### 文档说明
> 文档说明文档说明文档说明文档说明

### [预留目录]
```

```


## 🔅短信平台
-------------------
### 🐶获取注册短信验证码API
* URL：http://192.168.0.0:8888/MessCodeCenter/getMessCode1
* Method：POST
* Content-Type:application/json
* 参数：

#### Params：
| 名称      |    类型 | 描述  | 必须| 使用说明|
| :------- | :-------:| :--: |:--:|:--:|
| Mac  | String |  验MAC   |是|十六进制唯一标识|
| ts     |   String |  时间戳  |是|参与MAC计算|
| phoneNum      |    String | 手机号  |是||
#### 示例
```java
{
	"businessType": "17",
	"mac": "01146F0F08BB407D58BAC47D4902DCBB776571A2",
	"ts": "1534152343",
	"userID": "1001584"
}
```
#### Return（resData）：
| 名称      |    类型 | 描述  | 必须| 使用说明|
| :------- | :-------:| :--: |:--:|:--:|
| messCode  | String |  验证码  |是|验证码验证吗|
| time      |    String | 用户ID  |否||
#### 示例
```java
{
	"businessType": "17",
	"mac": "01146F0F08BB407D58BAC47D4902DCBB776571A2",
	"ts": "1534152343",
	"userID": "1001584"
}
```
#### 错误码：
| redCode  | resMess | 
| :------- | :-------|
| "00000000" | 成功  | 
| "E0000001"     | 请不要在一分钟内重复获取  | 

### 🐶登录短信验证码API
* URL：http://192.168.0.0:8888/MessCodeCenter/getMessCode2
* Method：POST
* Content-Type:application/json
* 参数：

#### Params：
| 名称      |    类型 | 描述  | 必须| 使用说明|
| :------- | :-------:| :--: |:--:|:--:|
| Mac  | String |  验MAC   |是|十六进制唯一标识|
| ts     |   String |  时间戳  |是|参与MAC计算|
| phoneNum      |    String | 手机号  |是||
#### Return（resData）：
| 名称      |    类型 | 描述  | 必须| 使用说明|
| :------- | :-------:| :--: |:--:|:--:|
#### 错误码：
| redCode  | resMess | 
| :------- | :-------|
| "00000000" | 登录成功  | 
| "E0000002"     | 验证吗错误  | 


## 🔅用户中心平台
-------------------
### 🐱上传头像
* URL：http://192.168.0.0:8888/MessCodeCenter/getMessCode1
* Method：POST
* Content-Type:application/json
* 参数：

#### Params：
| 名称      |    类型 | 描述  | 必须| 使用说明|
| :------- | :-------:| :--: |:--:|:--:|
| Mac  | String |  验MAC   |是|十六进制唯一标识|
| ts     |   String |  时间戳  |是|参与MAC计算|
| phoneNum      |    String | 手机号  |是||
#### Return（resData）：
| 名称      |    类型 | 描述  | 必须| 使用说明|
| :------- | :-------:| :--: |:--:|:--:|
#### 错误码：
| redCode  | resMess | 
| :------- | :-------|
| "00000000" | 登录成功  | 
| "E0000002"     | 验证吗错误  | 

## 🔅其他平台
