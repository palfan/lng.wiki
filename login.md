## apis/login/


###  功能说明

> 登录接口


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 否

### 请求参数

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
name  | true | string|用户名
passwd   | true | string|密码


### 返回结果

	实例
	
	成功
	{
	  "code": 200,
	  "data": {
	    "token": "c1e84dcf941111e5880d4437e62d3a05"
	  }
	}

	失败
	{
	  "msg": "incorrect passwd",
	  "code": -20106
	}


### 返回字段说明

字段名  |类型  |说明  
-------|------ | -------
code  | string|响应状态标志，200成功,其他失败
msg |string|出现异常时才返回该字段,为错误信息
data   | dict| 响应返回数据
.token|string|token




