## apis/stations/


###  功能说明

> 站点列表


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




### 请求实例

	{
		"token":"1579de40548511e5a5184437e62d3a05"
 	}


### 返回结果

	实例
	
	成功
	{
	  "code": 200,
	  "data": {
	    "stations": [
	      {
	        "sta_station_num": "000001",
	        "sta_station_name": "鑫沙燃气"
	      }
	    ]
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
.stations   | list| 站点列表
.stations.sta_station_num|string|站点编号    
.stations.sta_station_name|string|站点名
