# 古丽购与RLS商城合作对接api
>维护人员：**Chris**  
>创建时间：2018-11-02

## 接口简介
报价查询接口

## 接口详情

### 请求地址
/api/rls-price

### 请求类型
GET

### 请求参数
无

### 返回正确JSON示例
```javascript
{
    "state": {
        "code": 200,
        "msg": "ok"
    },
    "data": {
        "price": 30.22,  //RLS报价
        "cut_off_time": "2019-01-01 00:00:00",  //报价有效期
    }
}
```
### 返回错误JSON示例
```javascript
{
    "state": {
        "code": 500
        "msg": "服务器未知报错"
    }
}
```

## 接口简介
用户消费接口

## 接口详情

### 请求地址
/api/<openid:string>/incentive

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| openid | string | 是 | 用户的openid | - | - |

### 请求数据
```javascript
{
    "amount": 0.5   //奖励的RLS等值人民币数量 
}
```

### 返回正确JSON示例
```javascript
{
    "state": {
        "code": 200,
        "msg": "ok"
    },
    "data": {
        "active": yes|no,  //该用户是否激活
        "rls": 0.01     //本次奖励的RLS数量
        "rls_total": 0.11     //该用户持有的RLS总数量
        "value": 61.1105  //该用户持有RLS的价值
        "price": 55.55  //当前RLS的价格
    }
}
```
### 返回值说明
### 返回错误JSON示例
```javascript
{
    "state": {
        "code": 500
        "msg": "服务器未知报错"
    }
}
```











