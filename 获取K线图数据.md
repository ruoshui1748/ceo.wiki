### 获取K线图数据
#### 接入URL
/api/Market/Kline/period/15min/symbol/ceo_cny.json

***

#### 接入方式
get方式

***

#### 请求参数
| 参数名| 参数说明 | 参数示例 |
| :------:| :------: | :------: |
| symbol| 交易对 |ceo_qc |
| period| 时间间隔 |1min,3min,5min,15min,30min,1hour,2hour,4hour,6hour,12hour,1day,3day,1week|
***

#### 返回参数
```
{
    "status":"ok",
    "ts":1532055181154,
    "data":[
        {
            "id":1509189300,
            "amount":150,//成交量
            "open":1.1,//开盘价
            "close":1.2,//收盘价
            "low":1.1,//最低价
            "high":1.2//最高价
        },
        {
            "id":1509202800,
            "amount":8656.564623,
            "open":1.97,
            "close":1.99,
            "low":1.94,
            "high":2
        }
    ]
}
```