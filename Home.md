Welcome to the wiki wiki!
#### 1.1 二维码生成
接口名:total

接口交互:get

地址：http://120.77.44.129/yyt_web/api/erp/getqr

例子：
http://120.77.44.129/yyt_web/api/erp/getqr?phone=13810436365&id=1&orgid=1&sign=30907A1695AD3169C3C5CDF15D44B031

接口描述:获取用户二维码

注意：id + phone + orgid 不超过61个字节 ， 需要提供callback地址


##### request入参
| Parameter | 描述 |例子 |
|--------|--------|--------|
|id         |string     | 客户唯一id|
|phone      |string     | 客户手机号|
|orgid      |string     | 公司id    |
|sign       |string     | 按照顺序加密 id+phone+origid连接AES加密值    |
##### 出参（图片信息）

```
{
    "status": 1, //状态==1 正常 可以直接使用url ， 否则都不可用
    "msg": "ok",
    "url": "https://mp.weixin.qq.com/cgi-bin/showqrcode?ticket=gQEy8TwAAAAAAAAAAS5odHRwOi8vd2VpeGluLnFxLmNvbS9xLzAyYXRHMDhHdzBkcTMxMDAwMDAwN1IAAgQZ019YAwQAAAAA"
}
```



#### 1.2 消息推送
接口名:ordermsg

接口交互:post

地址：http://120.77.44.129/yyt_web/api/erp/ordermsg

接口描述:消息推送

##### Form入参
| Parameter | 描述 |例子 |
|--------|--------|--------|
|type           |string     | 类型|
|uid		|int        | 用户商城id    |
|data           |json       | 数据明细 根据type|
|sign           |string     | 按照顺序加密 type+uid+data+sign连接AES加密值    |
```
入参数据说明
type==0 订单确认
data结构
{
    “order”: 订单号,
    "des": 描述,
    "url": 地址，
    "money": 金额
}



type==1 订单状态变化通知
data结构
{
    “order”: 订单号,
    "status_des": 状态描述,
    "url": 地址，
    "des": 描述,
    "date":时间
}

```


##### 出参（图片信息）



```
{
    "status": 0, //状态>=0 推送成功
    "msg": "ok"
}
```

