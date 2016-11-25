# accounts api
查询所有账户
~~~
GET /api/v1/accounts
~~~
参数：
~~~
无
~~~
响应：
~~~
{
    "code": 0,
    "message": "success",
    "data": {
        "id": 1,
        "uuid": "uuid",
        "type": "",
        "mobile_number": "18112345678",
        "email": "xxx",
        "level": "1",
        "created_at": "",
        "updated_at": ""
    }
}
~~~

***
查询所有账户
~~~
GET /api/v1/accounts/:id
~~~
参数：
~~~
id: account id
~~~
响应：
~~~
{
    "code": 0,
    "message": "success",
    "data": {
        "id": 1,
        "uuid": "uuid",
        "type": "",
        "mobile_number": "18112345678",
        "email": "xxx",
        "level": "1",
        "created_at": "",
        "updated_at": ""
    }
}
~~~

***