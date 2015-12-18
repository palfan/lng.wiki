## apis/left/


###  功能说明

> 油气余量


### 支持格式

	json

### 请求方式

	post

### 是否需要登录
> 是

### 请求参数

字段名  |是否必须  |类型  |说明 
-------|------ | -------|------
token|true|string|token
station_num|true|string|站点编号




### 请求实例
	{
    
	    "token": "1e3a12c0941311e593854437e62d3a05",
	    "station_num": "100001"
 	}

### 返回结果

	实例
	
	成功
	{
	  "code": 200,
	  "data": {
		    "left_days": 4,
		    "left_cap": 3500,
		    "total_cap": "40000.00"
		  }
		}


	失败
	{
	  "msg": "token has expired",
	  "code": -20110
	}


### 返回字段说明

字段名  |类型  |说明  
-------|------ | -------
code  | string|响应状态标志，200成功,其他失败
msg |string|出现异常时才返回该字段,为错误信息
data   | dict| 响应返回数据    
.total_cap| string| 总容量
.left_cap|string|余量
.left_days|string|预计可用天数
