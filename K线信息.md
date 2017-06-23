**URI：**  
    　　https://www.bitstar.com/api/v1/market/kline/{businessType}/{ktype}?size={size} （GET）  
    **参数说明：**  
    businessType：见第一节（[通用参数说明](https://github.com/bitstarcom/BitStar-API/wiki/通用参数说明)）    
            ktype 表示K线类型   
            　　1min：一分钟K线 ，  
            　　5min：五分钟K线 ，  
            　　15min：十五分钟K线 ，   
            　　30min：三十分钟K线 ，   
            　　1hour：一小时K线 ，     
            　　2hour：二小时K线 ，     
            　　4hour：四小时K线 ，     
            　　12hour：十二小时K线 ，      
            　　1day：每日K线，     
            　　1week：每周K线，        
            　　1month：每月K线     
        size：需要获取的深度数量，非必填，默认300.   
    **返回值格式：**   

        {   
        	"list":[  
        	       {    
                		"time":<时间戳>,    
                		"open",<开盘价>，   
                		"high",<最高价>，   
                		"close",<收盘价>，  
                		"low",<最低价>，    
                		"vol",<成交量>  
        	       },   
        	       {    
                		"time":<时间戳>,    
                		"open",<开盘价>，   
                		"high",<最高价>，   
                		"close",<收盘价>，  
                		"low",<最低价>，    
                		"vol",<成交量>  
        	       },   
        	       ...  
        	]   
        }   
**额外说明：**  
    	time为long型，vol为数字数字货币成交量