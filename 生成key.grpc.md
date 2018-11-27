接口详情 > 生成key

***

### 生成key

通过该接口可以获得key和绑定相关信息.

* 服务:TSVService

* 接口名:generateKey

* header字段

| 名称 | 类型 | 必填 | 限制 | 描述 |
| ---- | ---- | ---- | ---- | ---- |
| sign | string | 是 | 无 | 对请求body进行protobuf序列化后签名 |

* 请求字段

| 名称 | 类型 | 必填 | 限制 | 描述 |
| ---- | ---- | ---- | ---- | ---- |
| session_id | string | 是 | length >=1 length <=128 | session id |
| label | string | 是 | length >=1 length <=128 | 用户标识 |
* 请求示例

```javascript
{
  "session_id": "string",
  "session_id": "string"
}
```

* 应答

| 名称 | 类型 | 必填 | 限制 | 描述 |
| ---- | ---- | ---- | ---- | ---- |
| key | string | 是 | length >=1 length <=32 | key |
| provider_name | string | 是 | length >=1 length <=128 | 服务名称 |
| qr_url | text | 是 | length >=1 length <=16777215 | 二维码url |
| label | string | 是 | length >=1 length <=128 | 用户标识 |
| bind_api | text | 是 | length >=1 length <=16777215 | 绑定回调地址 |

* 应答示例

```javascript
{
  "key": "string",
  "provider_name": "string",
  "qr_url": "string",
  "label": "string",
  "bind_api": "string"
}
