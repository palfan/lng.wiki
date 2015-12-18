## apis/today/


###  功能说明

> 今日油气交易统计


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
	    "total_income": 8237.35,
	    "vol_by_hour": {
	      "0": 0,
	      "1": 0,
	      "2": 0,
	      "3": 173.99,
	      "4": 140.74,
	      "5": 0,
	      "6": 0,
	      "7": 0,
	      "8": 314.85,
	      "9": 121.57,
	      "10": 0,
	      "11": 305.18,
	      "12": 42.92,
	      "13": 0,
	      "14": 0,
	      "15": 0,
	      "16": 173.41,
	      "17": 139.37,
	      "18": 0,
	      "19": 229.74,
	      "20": 0,
	      "21": 240.47,
	      "22": 0,
	      "23": 126.82
	    },
	    "vol_by_price": [
	      {
	        "total_volume": 2009.06,
	        "total_money": 8237.35,
	        "trade_price": "4.10"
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
.total_income   | string| 今日总收入
.vol_by_price|list|group by单价,今日交易统计列表   
.vol_by_price.trade_price|string|单价
.vol_by_price.total_volume|string|以该单价成交的总油气量
.vol_by_price.total_money|string|以该单价成交的总收入
.vol_by_hour|dict|group by每小时, 统计每小时的交易量列表
.vol_by_hour.0|string|0点-1点的总交易油气量
.vol_by_hour.1|string|1点-2点的总交易油气量
.vol_by_hour.2|string|2点-3点的总交易油气量
.....|....|.....以此类推，直到当前小时-1,比如当前14点,则统计到13以表示13-14时的交易量
