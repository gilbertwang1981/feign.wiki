基于Feign9.5.0开发的httpclient组件feign-marshttpclient，目的是配合自研服务注册发现中心，实现报文的路由/转发；对于应用程序来说，之前怎么使用feign调用服务，现在也是怎么使用，唯一不同的是，@FeignClient注解的url属性，需要用服务名调用接口，比如：

@FeignClient(name = "message-center-statis-service" , url = "http://message-center-statis-service（服务名）/service/monitor")

public interface FeignTestService {	
        
        @RequestMapping(value = "/get_ips_by_service")
        public String testGet(@RequestParam("service") String service);
}

也可以替换回apache的feign-httpclient，以及google的feign-okhttpclient；使用了独立的maven子模块开发，版本升级影响最小化；
