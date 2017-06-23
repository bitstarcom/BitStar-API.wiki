**URI:**  
        https://www.bitstar.com/api/v1/market/ticker/{businessType} （GET）  
    **参数说明：**  
        businessType见第一节（[通用参数说明](https://github.com/bitstarcom/BitStar-API/wiki/通用参数说明)）  
    **返回值格式：**  

        {
	        "date":<服务器的时间>,    
	        "buy":<买一价>,          
	        "high":<最高价>,
	        "last":<最新价>,
	        "low":<最低价>,
	        "sell":<卖一价>,
	        "vol":<最近24小时成交量>        
        }   
**额外说明：**  
        vol为数字货币的数量，data为long型