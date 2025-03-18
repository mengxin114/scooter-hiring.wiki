# 1.user api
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
