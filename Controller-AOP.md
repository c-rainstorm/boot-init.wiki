# Controller-AOP

Controller AOP 用来打印入参、响应、异常处理，绑定异常，可以极大的简化 Controller 的开发。

```java
@Aspect
@Component
public class ControllerLog {

    //自定义的一些配置，本类中用到的是 me.rainstorm.boot.log-params-prefix，用于指定需要打印入参的包前缀（或全类名）
    @Resource
    private SelfDefineProperties selfDefineProperties;

    // 切面是 controller 下面 public，响应是 me.rainstorm.boot.domain.response.Response 或其子类的所有方法
    @Around("execution(public me.rainstorm.boot.domain.response.Response me.rainstorm.boot.controller..*(..))")
    public Object log(ProceedingJoinPoint joinPoint) {
        long startTime = System.currentTimeMillis();
        String category = null;
        String logMethodName = null;
        Object[] args = null;
        Object result = null;
        Throwable t = null;
        try {
            // 类名
            category = joinPoint.getSignature().getDeclaringType().getSimpleName();
            // 方法名
            logMethodName = joinPoint.getSignature().getName();
            // 过滤掉不需要打印的参数，并处理绑定异常，若有绑定异常则抛出 CommonBizException(ResponseCodeEnum.BAD_REQUEST)
            args = filterArgs(joinPoint.getArgs());

            // controller 执行
            result = joinPoint.proceed();
        } catch (Throwable e) {
            // 有任意异常，响应失败
            t = e;
            IResponse response = new Response();
            // failure 方法内部对 异常类型进行判断，如果是  CommonBizException，则响应具体的业务异常码及描述信息，否则响应内部服务器错误异常码
            result = response.failure(e);
        } finally {
            // 输出日志
            LogUtil.log(LogBuilder.init(category, logMethodName)
                    .setLevel(t == null ? LogLevel.INFO : LogLevel.ERROR)
                    .setStartTime(startTime)
                    .setTraceEntity(args, result)
                    .setMessage(t == null ? null : t.getMessage(), t).build());
        }
        return result;
    }


    private Object[] filterArgs(Object[] args) {
        if (args == null || args.length == 0) {
            return new Object[0];
        }

        List<Object> newArgs = new ArrayList<>(args.length);
        BindingResult bindingResult = null;

        for (Object arg : args) {
            // 为空添加 null
            if (arg == null) {
                newArgs.add("null");
                continue;
            }

            if (arg instanceof BindingResult) {
                bindingResult = (BindingResult) arg;
                continue;
            }

            // 若包前缀在配置中，则保留参数
            String fullClassName = arg.getClass().getName();
            for (String basePackage : selfDefineProperties.getLogParamsPrefix()) {
                if (fullClassName.startsWith(basePackage)) {
                    newArgs.add(arg);
                    break;
                }
            }
        }

        // 若有绑定异常，则瓶装错误信息后抛出异常
        if (bindingResult != null && bindingResult.hasErrors()) {
            StringJoiner errorInfo = new StringJoiner(";");
            for (ObjectError error : bindingResult.getAllErrors()) {
                errorInfo.add(error.getDefaultMessage());
            }

            throw new CommonBizException(errorInfo.toString(), ResponseCodeEnum.BAD_REQUEST);
        }

        return newArgs.toArray();
    }
}
```
