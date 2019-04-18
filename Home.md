# seeker 接口文档定义
### 请求方式
#### POST/GET
#### 服务器地址：`www.ajiapin.com`
### 请求头信息

   参数|类型|说明
   :--:|:--:|:--:
   device_id|`string`|设备唯一标识
   source|`String`|设备类型：iphone&andorid
   token|`String`|用户token，若未登录，不需要token

### 公共返回参数

   参数|类型|说明
   :--:|:--:|:--:
   code|`Int`|返回状态码，200为成功
   msg|`String`|返回请求信息
   data|`JSON`|返回结果，JSON格式

#### 登录相关接口

**1.密码登录**

请求方式：POST
请求参数：JSON/表单
请求URL：`/userLogin`

参数|类型|说明
:--:|:--:|:--:
phone|`String`|用户的手机号
password|`String`|用户密码

返回参数|类型|说明
:--:|:--:|:--:
token|`String`|用户的标识
user|`Json`|用户基本信息

user|类型|说明
:--:|:--:|:--:
userID|`String`|用户的ID
nickName|`String`|用户的名称
phone|`String`|用户手机号
sexy|`Bool`|用户的性别1-男，0-女
isCertification|`Bool`|是否实名认证
userImage|`String`|用户头像的url
introduce|`String`|用户介绍
birthDay|`String`|用户的生日
seekCount|`Int`|寻宝点
takeCount|`String`|挖宝点
score|`String`|用户积分
luckScore|`String`|运气值

**2.手机号登录**

 请求方式：POST
 请求参数：JSON/表单
 请求URL：`/userPhoneLogin`

参数|类型|说明
:--:|:--:|:--:
phone|`String`|用户的手机号
sms_code|`String`|短信验证码

返回参数|类型|说明
:--:|:--:|:--:
token|`String`|用户的标识
user|`Json`|同密码登录

**3.注册**
请求方式：POST
请求参数：JSON/表单
请求URL：`/userSignUp`

参数|类型|说明
:--:|:--:|:--:
phone|`String`|用户的手机号
sms_code|`String`|短信验证码
password|`String`|用户密码

返回参数|类型|说明
:--:|:--:|:--:
token|`String`|用户的标识

**4.填写用户信息**
请求方式：POST
请求参数：JSON/表单
请求URL：`/editUserInfo`

参数|类型|说明
:--:|:--:|:--:
nickName|`String`|用户的昵称
userImage|`Data`|用户头像
sexy|`Bool`|用户的性别1-男，0-女
birthDay|`String`|用户的生日
userDec|`String`|用户的签名
userID|`String`|用户的ID

#### 首页相关接口

**1.获取用户寻宝/挖宝点数**
请求方式：POST
请求参数：JSON/表单
请求URL：`/getUserCount`

返回参数|类型|说明
:--:|:--:|:--:
nickName|`String`|用户的昵称
seekCount|`Int`|寻宝点
takeCount|`Int`|挖宝点
score|`String`|积分
luckScore|`String`|运气值

**2.获取用户附近宝藏**
请求方式：POST
请求参数：JSON/表单
请求URL：`/getMapTreasure`

参数|类型|说明
:--:|:--:|:--:
longitude|`double`|用户所在位置的经度，保留6位
latitude|`double`|用户所在位置的经度，保留6位
range|`Int`|寻找的半径距离，单位KM
level|`String`|normal-普通用户，senior-高级用户

返回参数|类型|说明
:--:|:--:|:--:
treasureList|`Array`|寻找到宝藏
seekCount|`Int`|寻宝点
takeCount|`Int`|挖宝点
score|`String`|积分
luckScore|`String`|运气值

返回参数|类型|说明
:--:|:--:|:--:
treasure|`Dictionary`|宝藏信息

返回参数|类型|说明
:--:|:--:|:--:
treasureName|`String`|宝藏名称
treasureID|`String`|宝藏ID
treasureLongitude|`double`|宝藏经度
treasureLatitude|`double`|宝藏纬度
treasureRange|`double`|宝藏有效的范围，单位KM
treasureLevel|`double`|normal-普通宝藏，senior-高级宝藏
treasureHighest|`String`|宝藏最高奖励
treasureEndTime|`String`|宝藏结束时间
treasureType|`String`|redPacket-红包，text-文字，voice-语音，video-视频

**3.开始挖宝**
请求方式：POST
请求参数：JSON/表单
请求URL：`/digTreasure`

参数|类型|说明
:--:|:--:|:--:
longitude|`double`|用户所在位置的经度，保留6位
latitude|`double`|用户所在位置的经度，保留6位

返回参数|类型|说明
:--:|:--:|:--:
getTreaState|`Int`|状态:1-得到，0-未得到
getTreaName|`String`|获取的宝贝名称
getTreaNameID|`String`|获取的宝贝ID
getTreaDecs|`String`|获取的宝贝描述
getTreaType|`String`|redPacket-红包，text-文字，voice-语音，video-视频
getTreaTime|`String`|获取宝贝的时间


**3.宝藏最新获取列表**
请求方式：POST
请求参数：JSON/表单
请求URL：`/getTreasureList`

参数|类型|说明
:--:|:--:|:--:
treasureID|`String`|宝藏的id
treasurePage|`int`|页码0代表最新
treasurePageList|`int`|一页多少条数据默认10条

返回参数|类型|说明
:--:|:--:|:--:
getTreaList|`Array`|获取的列表

返回参数|类型|说明
:--:|:--:|:--:
listUserName|`String`|获取奖品的用户名称
listTreaName|`String`|获取奖品的名称
listTreaTime|`String`|获取奖品的时间

**4.我获取的列表**
请求方式：POST
请求参数：JSON/表单
请求URL：`/getMyTreasureList`

参数|类型|说明
:--:|:--:|:--:
treasureID|`String`|宝藏的id
treasurePage|`int`|页码0代表最新
treasurePageList|`int`|一页多少条数据默认10条

返回参数|类型|说明
:--:|:--:|:--:
myTreaList|`Array`|获取的列表

返回参数|类型|说明
:--:|:--:|:--:
listTreaName|`String`|获取奖品的名称


#### 我的页面相关接口

**1.获取用户信息**
请求方式：POST
请求参数：JSON/表单
请求URL：`/getUserInfo`

返回参数|类型|说明
:--:|:--:|:--:
nickName|`String`|用户的名称
phone|`String`|用户手机号
sexy|`Bool`|用户的性别1-男，0-女
isCertification|`Bool`|是否实名认证
userImage|`String`|用户头像的url
introduce|`String`|用户介绍
birthDay|`String`|用户的生日
seekCount|`Int`|寻宝点
takeCount|`String`|挖宝点
score|`String`|用户积分
luckScore|`String`|运气值
balance|`float`|钱包余额

**2.获取钱包信息**
请求方式：POST
请求参数：JSON/表单
请求URL：`/walletInfo`

参数|类型|说明
:--:|:--:|:--:
page|`int`|0代表最新页面
pageList|`int`|10-代表10条数据，默认10条

返回参数|类型|说明
:--:|:--:|:--:
balance|`float`|余额
balanceList|`Array`|余额列表

返回参数|类型|说明
:--:|:--:|:--:
sourceType|`String`|seeker-官方红包,jasen（用户名）-个人红包
sourcePlace|`String`|获取的地方
sourceTime|`String`|获取的时间
money|`String`|获取的金额


**3.获取已得到的信息**
请求方式：POST
请求参数：JSON/表单
请求URL：`/getAllList`

参数|类型|说明
:--:|:--:|:--:
page|`int`|0代表最新页面
pageList|`int`|10-代表10条数据，默认10条

返回参数|类型|说明
:--:|:--:|:--:

allList|`Array`|余额列表

返回参数|类型|说明
:--:|:--:|:--:
sourceType|`String`|redPacket-红包,text-文字，voice-语音，video-视频
sourcePlace|`String`|获取的地方
sourceTime|`String`|获取的时间
sourceName|`String`|宝贝名称


**4.修改昵称信息**
请求方式：POST
请求参数：JSON/表单
请求URL：`/editNickName`

参数|类型|说明
:--:|:--:|:--:
newName|`String`|最新的名称


**5.修改签名信息**
请求方式：POST
请求参数：JSON/表单
请求URL：`/editUserDec`

参数|类型|说明
:--:|:--:|:--:
userDec|`String`|最新的签名

**6.修改头像信息**
请求方式：POST
请求参数：JSON/表单
请求URL：`/editUserImage`

参数|类型|说明
:--:|:--:|:--:
userImage|`data`|用户头像

**7.实名认证**
请求方式：POST
请求参数：JSON/表单
请求URL：`/verifyCertification`

参数|类型|说明
:--:|:--:|:--:
realName|`String`|姓名
IDCard|`String`|身份证号


**8.邀请好友**
请求方式：POST
请求参数：JSON/表单
请求URL：`/inviteFriend`

参数|类型|说明
:--:|:--:|:--:
userId|`String`|用户的ID

返回参数|类型|说明
:--:|:--:|:--:
inviteCode|`String`|邀请码

