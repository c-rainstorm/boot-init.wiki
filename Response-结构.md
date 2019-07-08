![DataResponse 类图](http://image.rainstorm.vip/boot-init/wiki/data-response.png)

后续需要定制特殊用途的 `Response` 可以直接拓展 `BaseResponse` 类。

使用这个继承结构作为 `Response` 的 Controller 接口能够自动加入 AOP 日志监控，详情参见 AOP 模块