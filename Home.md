Welcome to the wiki wiki!
#### 1.1 二维码生成
接口名:total

接口交互:get

地址：http://ip:port/ytt/openapi/qrcode

测试地址:暂无

接口描述:获取用户二维码



##### request入参
| Parameter | 描述 |例子 |
|--------|--------|--------|
|id         |string     | 客户唯一id|
|phone      |string     | 客户手机号|
|orgid      |string     | 公司id    |
|callback   |string     | 回传地址(回传时会按照给定的地址 + ?id=xx&shop_uid=xx )    |
|sign       |string     | 按照字段顺序 id+phone+origid连接加密值    |
##### 出参（图片信息）
