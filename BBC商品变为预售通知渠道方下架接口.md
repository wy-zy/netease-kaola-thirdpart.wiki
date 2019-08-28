1. 预售通知下架申请
2. 预售通知下架接口介绍
3. 请求参数示例
4. 正常响应示例
5. 异常响应示例
6. 错误码说明
7. 签名Api使用说明
### 预售通知下架申请
> 测试环境请提供收件邮箱至王艳霞 wangyanxia@corp.netease.com，邮件内容提供回调URL，线上环境请附带上渠道号
技术申请人：王艳霞 wangyanxia@corp.netease.com
如果不在，可以联系：邹颖 hzzouying@corp.netease.com  
### 预售通知下架接口介绍
渠道方申请预售通知下架后，如果商品变为预售状态，则通知渠道方下架该商品。
### 请求实例
| 参数名称 | 参数类型 | 是否必须 | 描述 |  备注 |
|    :---:     |     :---:      |     :---:     |   :---:        | :---:|
| sign  | string  | 是   |  签名  |   |
| info  | string  | 是   | 预售商品列表的json string  |List<Long>预售商品id列表   |
### 请求参数示例
清注意：contentType为application/x-www-form-urlencoded，不是application/json
> {
	"sign": "CD8ED31B39CE58443D75776EC18EA702",
	"info": "[123,234]"
}
### 正常响应示例
> {"recCode":200, "recMeg":"操作成功"}
### 异常响应示例
> {"recCode":300, "recMeg":"无响应"}
### 错误码说明
| 状态码 | 描述 | 处理 |
|    :---:     |     :---:      |     :---:     |
| 200   | 渠道方接收成功     | 无需处理    |
| 201   | 渠道方接收失败      | 重试      |
### 签名Api使用说明
> 分销API回调接口加密签名方式： sign=MD5(渠道方secretKey+“info”+info+渠道方secretKey)
* java代码示例：

       `public static void main(String[] args) throws JSONException {
		Pojo pojo = new Pojo();
		pojo.setGoodsId(goodsId);
		pojo.setChangeTypes(changeTypes);
		pojo.setSkuId(skuId);
		pojo.setChannel(channelId);
		pojo.setUpdateTime(System.currentTimeMillis());
		
		String secretKey = "渠道方的secretKey";
		String callbackUrl = "渠道方回调Url";

		//需要传送的info信息
		String info = JSONObject.toJSONString(pojo);
		String sendInfo = secretKey+"info"+info+secretKey;
		//根据sendInfo生成密钥
		String sign = DigestUtils.md5Hex(sendInfo).toUpperCase();

		Map map = new HashMap<>();
		map.put("info", info);
		map.put("sign", sign);
		String response = HttpClientUtils.post(callbackUrl, map);
	   }`