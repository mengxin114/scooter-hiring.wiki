# # # 1.user api
## login
<span>接口地址</span>
/api/uer/login/
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Post |

<span>请求参数说明</span>
| 参数 | 类型 | 必填 |说明|
| ---  | --- | ---- | --- |
| user_name | String | Yes | 用户名 |
| password | String | Yes | 用户密码 |

<span>返回参数说明</span>
| 参数 | 类型 | 说明 |
| --- | --- | --- |
| code | String | 状态码 |
| msg | String | 执行结果消息 |
| data | null | 返回数据 |

返回示例
{
  "code": 200,
  "msg": "success",
  "data": null
}

## register
<span>接口地址</span>
/api/user/register/
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Post |

<span>请求参数说明</span>
| 参数 | 类型 | 必填 |说明|
| ---  | --- | ---- | --- |
| user_name | String | Yes | 新建用户名 |
| password | String | Yes | 新建用户密码 |
| password_confirm | String | Yes | 密码再次确认 |

<span>返回参数说明</span>
| 参数 | 类型 | 说明 |
| --- | --- | --- |
| code | String | 状态码 |
| msg | String | 执行结果消息 |

返回示例
{
    "msg": "success",
    "code": 200
}

## rename
<span>接口地址</span>
/api/uer/rename/
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Post |

<span>请求参数说明</span>
| 参数 | 类型 | 必填 |说明|
| ---  | --- | ---- | --- |
| new_user_name | String | Yes | 新用户名 |

<span>返回参数说明</span>
| 参数 | 类型 | 说明 |
| --- | --- | --- |
| code | String | 状态码 |
| msg | String | 执行结果消息 |
| data | null | 返回数据 |

返回示例
{
  "code": 200,
  "msg": "success",
  "data": null
}
# 2.scooter api

## get all scooters  
<span>接口地址</span>  
/api/scooters  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Get |

<span>请求参数说明</span>  
无  

<span>返回参数说明</span>  
| 参数 | 类型 | 说明 |
| --- | --- | --- |
| id | Integer | 滑板车ID |
| model | String | 车型 |
| status | String | 状态（如 AVAILABLE） |
| pricePerHour | Float | 每小时价格 |
| batteryLevel | Integer | 电量百分比 |
| latitude | Float | 纬度 |
| longitude | Float | 经度 |
| createdAt | String | 创建时间 |
| updatedAt | String | 更新时间 |

返回示例  
[
  {
    "id": 0,
    "model": "string",
    "status": "AVAILABLE",
    "pricePerHour": 0,
    "batteryLevel": 0,
    "latitude": 0,
    "longitude": 0,
    "createdAt": "2025-03-25T14:01:59.416Z",
    "updatedAt": "2025-03-25T14:01:59.416Z"
  }
]

---

## get available scooters  
<span>接口地址</span>  
/api/scooters/available  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Get |

<span>请求参数说明</span>  
无  

<span>返回参数说明</span>  
同“get all scooters”

返回示例  
[
  {
    "id": 0,
    "model": "string",
    "status": "AVAILABLE",
    "pricePerHour": 0,
    "batteryLevel": 0,
    "latitude": 0,
    "longitude": 0,
    "createdAt": "2025-03-25T14:02:12.415Z",
    "updatedAt": "2025-03-25T14:02:12.415Z"
  }
]

---

## get scooter details  
<span>接口地址</span>  
/api/scooters/{id}  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Get |

<span>请求参数说明</span>  
| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | Integer | Yes | 滑板车ID |

<span>返回参数说明</span>  
| 参数 | 类型 | 说明 |
| --- | --- | --- |
| id | Integer | 滑板车ID |
| model | String | 车型 |
| status | String | 状态 |
| pricePerHour | Float | 每小时价格 |
| batteryLevel | Integer | 电量百分比 |
| latitude | Float | 纬度 |
| longitude | Float | 经度 |
| createdAt | String | 创建时间 |
| updatedAt | String | 更新时间 |

返回示例  
{
  "id": 0,
  "model": "string",
  "status": "AVAILABLE",
  "pricePerHour": 0,
  "batteryLevel": 0,
  "latitude": 0,
  "longitude": 0,
  "createdAt": "2025-03-25T14:01:43.593Z",
  "updatedAt": "2025-03-25T14:01:43.593Z"
}

---

## delete scooter  
<span>接口地址</span>  
/api/scooters/{id}  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Delete |

<span>请求参数说明</span>  
| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | Integer | Yes | 滑板车ID |

<span>返回参数说明</span>  
| 参数 | 类型 | 说明 |
| --- | --- | --- |
| code | Integer | 状态码 |
| msg | String | 消息 |

返回示例  
{
  "code": 200,
  "msg": "OK"
}
## update scooter  
<span>接口地址</span>  
/api/scooters/{id}  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Put |

<span>请求参数说明</span>  
| 参数 | 类型 | 必填 |说明|
| --- | --- | --- | --- |
| id | Integer | Yes | 滑板车ID |

<span>请求体说明</span>  
| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| model | String | Yes | 滑板车型号 |
| status | String | Yes | 状态（如 AVAILABLE） |
| pricePerHour | Float | Yes | 每小时价格 |
| batteryLevel | Integer | Yes | 电量百分比 |
| latitude | Float | Yes | 纬度 |
| longitude | Float | Yes | 经度 |
| createdAt | String | Yes | 创建时间 |
| updatedAt | String | Yes | 更新时间 |

返回示例  
{
  "id": 0,
  "model": "string",
  "status": "AVAILABLE",
  "pricePerHour": 0,
  "batteryLevel": 0,
  "latitude": 0,
  "longitude": 0,
  "createdAt": "2025-03-25T15:16:57.934Z",
  "updatedAt": "2025-03-25T15:16:57.934Z"
}

---

## update scooter status  
<span>接口地址</span>  
/api/scooters/{id}/status  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Put |

<span>请求参数说明</span>  
| 参数 | 类型 | 必填 |说明|
| --- | --- | --- | --- |
| id | Integer | Yes | 滑板车ID |
| status | String | Yes | 新状态（如 AVAILABLE、IN_USE、UNAVAILABLE） |

返回示例  
{
  "id": 0,
  "model": "string",
  "status": "AVAILABLE",
  "pricePerHour": 0,
  "batteryLevel": 0,
  "latitude": 0,
  "longitude": 0,
  "createdAt": "2025-03-25T15:17:13.273Z",
  "updatedAt": "2025-03-25T15:17:13.273Z"
}

---

## update scooter location  
<span>接口地址</span>  
/api/scooters/{id}/location  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Put |

<span>请求参数说明</span>  
| 参数 | 类型 | 必填 |说明|
| --- | --- | --- | --- |
| id | Integer | Yes | 滑板车ID |
| latitude | Float | Yes | 新纬度 |
| longitude | Float | Yes | 新经度 |

返回示例  
{
  "id": 0,
  "model": "string",
  "status": "AVAILABLE",
  "pricePerHour": 0,
  "batteryLevel": 0,
  "latitude": 0,
  "longitude": 0,
  "createdAt": "2025-03-25T15:17:28.863Z",
  "updatedAt": "2025-03-25T15:17:28.863Z"
}

---

## update scooter battery  
<span>接口地址</span>  
/api/scooters/{id}/battery  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Put |

<span>请求参数说明</span>  
| 参数 | 类型 | 必填 |说明|
| --- | --- | --- | --- |
| id | Integer | Yes | 滑板车ID |
| batteryLevel | Integer | Yes | 电量百分比（0-100） |

返回示例  
{
  "id": 0,
  "model": "string",
  "status": "AVAILABLE",
  "pricePerHour": 0,
  "batteryLevel": 0,
  "latitude": 0,
  "longitude": 0,
  "createdAt": "2025-03-25T15:17:56.264Z",
  "updatedAt": "2025-03-25T15:17:56.264Z"
}
## create scooter  
<span>接口地址</span>  
/api/scooters  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Post |

<span>请求参数说明</span>  
无  

<span>请求体说明</span>  
| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| model | String | Yes | 滑板车型号 |
| status | String | Yes | 状态（如 AVAILABLE） |
| pricePerHour | Float | Yes | 每小时价格 |
| batteryLevel | Integer | Yes | 电量百分比 |
| latitude | Float | Yes | 纬度 |
| longitude | Float | Yes | 经度 |
| createdAt | String | Yes | 创建时间 |
| updatedAt | String | Yes | 更新时间 |

返回示例  
{
  "id": 0,
  "model": "string",
  "status": "AVAILABLE",
  "pricePerHour": 0,
  "batteryLevel": 0,
  "latitude": 0,
  "longitude": 0,
  "createdAt": "2025-03-25T15:22:41.822Z",
  "updatedAt": "2025-03-25T15:22:41.822Z"
}
# 3.payment api

## get payment by id  
<span>接口地址</span>  
/api/payments/{id}  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Get |

<span>请求参数说明</span>  
| 参数 | 类型 | 必填 |说明|
| --- | --- | --- | --- |
| id | Integer | Yes | 支付ID |

<span>返回参数说明</span>  
| 参数 | 类型 | 说明 |
| --- | --- | --- |
| id | Integer | 支付ID |
| orderId | Integer | 订单ID |
| amount | Float | 支付金额 |
| paymentMethod | String | 支付方式 |
| status | String | 支付状态（如 PENDING） |
| transactionId | String | 交易号 |
| createdAt | String | 创建时间 |
| updatedAt | String | 更新时间 |

返回示例  
{
  "id": 0,
  "orderId": 0,
  "amount": 0,
  "paymentMethod": "string",
  "status": "PENDING",
  "transactionId": "string",
  "createdAt": "2025-03-25T15:26:27.520Z",
  "updatedAt": "2025-03-25T15:26:27.520Z"
}

---

## get payment by transaction id  
<span>接口地址</span>  
/api/payments/transaction/{transactionId}  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Get |

<span>请求参数说明</span>  
| 参数 | 类型 | 必填 |说明|
| --- | --- | --- | --- |
| transactionId | String | Yes | 交易号 |

<span>返回参数说明</span>  
同“get payment by id”

返回示例  
{
  "id": 0,
  "orderId": 0,
  "amount": 0,
  "paymentMethod": "string",
  "status": "PENDING",
  "transactionId": "string",
  "createdAt": "2025-03-25T15:27:28.068Z",
  "updatedAt": "2025-03-25T15:27:28.068Z"
}

---

## get payment by status  
<span>接口地址</span>  
/api/payments/status/{status}  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Get |

<span>请求参数说明</span>  
| 参数 | 类型 | 必填 |说明|
| --- | --- | --- | --- |
| status | String | Yes | 支付状态（如 PENDING、COMPLETED） |

<span>返回参数说明</span>  
同“get payment by id”

返回示例  
{
  "id": 0,
  "orderId": 0,
  "amount": 0,
  "paymentMethod": "string",
  "status": "PENDING",
  "transactionId": "string",
  "createdAt": "2025-03-25T15:27:42.726Z",
  "updatedAt": "2025-03-25T15:27:42.726Z"
}

---

## get payment by order id  
<span>接口地址</span>  
/api/payments/order/{orderId}  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Get |

<span>请求参数说明</span>  
| 参数 | 类型 | 必填 |说明|
| --- | --- | --- | --- |
| orderId | Integer | Yes | 订单ID |

<span>返回参数说明</span>  
同“get payment by id”

返回示例  
{
  "id": 0,
  "orderId": 0,
  "amount": 0,
  "paymentMethod": "string",
  "status": "PENDING",
  "transactionId": "string",
  "createdAt": "2025-03-25T15:27:55.658Z",
  "updatedAt": "2025-03-25T15:27:55.658Z"
}
## create payment  
<span>接口地址</span>  
/api/payments  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Post |

<span>请求参数说明</span>  
| 参数 | 类型 | 必填 |说明|
| --- | --- | --- | --- |
| orderId | Integer | Yes | 订单ID |
| paymentMethod | String | Yes | 支付方式（如 credit_card, wechat, alipay） |

<span>返回参数说明</span>  
| 参数 | 类型 | 说明 |
| --- | --- | --- |
| id | Integer | 支付ID |
| orderId | Integer | 订单ID |
| amount | Float | 支付金额 |
| paymentMethod | String | 支付方式 |
| status | String | 状态（如 PENDING） |
| transactionId | String | 交易号 |
| createdAt | String | 创建时间 |
| updatedAt | String | 更新时间 |

返回示例  
{
  "id": 0,
  "orderId": 0,
  "amount": 0,
  "paymentMethod": "string",
  "status": "PENDING",
  "transactionId": "string",
  "createdAt": "2025-03-25T15:28:09.473Z",
  "updatedAt": "2025-03-25T15:28:09.473Z"
}

---

## update payment status  
<span>接口地址</span>  
/api/payments/{id}/status  
| 返回格式 | 请求方式 |
| ---  | --- |
| Json  | Put |

<span>请求参数说明</span>  
| 参数 | 类型 | 必填 |说明|
| --- | --- | --- | --- |
| id | Integer | Yes | 支付ID |
| status | String | Yes | 状态（如 PENDING、COMPLETED、FAILED） |

<span>返回参数说明</span>  
同“create payment”

返回示例  
{
  "id": 0,
  "orderId": 0,
  "amount": 0,
  "paymentMethod": "string",
  "status": "PENDING",
  "transactionId": "string",
  "createdAt": "2025-03-25T15:28:33.539Z",
  "updatedAt": "2025-03-25T15:28:33.539Z"
}
