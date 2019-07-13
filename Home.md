# HOME

Welcome to the boot-init wiki!

## 通用约定

1. 入参、响应日志打印、绑定异常处理，业务/系统异常统一由 AOP 处理
1. `Controller` 层只进行响应封装。
1. `Controller` 层响应统一使用 `Response` 体系。
1. `Service` 层只进行业务逻辑处理，有业务异常直接抛出 `CommonBizException` 交由 AOP 层处理。

- [Controller AOP](./Controller-AOP.md)

## DEMO

### `Controller`

```java
@ApiOperation(value = "注册")
@PostMapping("signup")
public Response<Boolean> signup(@RequestBody @Valid SignUpRequest signUpRequest, BindingResult bindingResult) {
  User userModel = convertToModel(signUpRequest);

  userModel.setBirthday(signUpRequest.getBirthday());
  if (Objects.nonNull(signUpRequest.getGender())) {
      userModel.setGender(signUpRequest.getGender().getCode());
  }

  Boolean success = userService.signUp(userModel);

  return new Response<>(Boolean.TRUE.equals(success));
}
```

### `Service`

```java
@Override
public Boolean signUp(User user) {
  final String logMethodName = "signUp";

  User query = new User();
  query.setUsername(user.getUsername());

  if (userExist(query)) {
      throw new CommonBizException("用户已存在", ResponseCodeEnum.BIZ_500_0001);
  }

  user.setCreatedBy(LocalHost.getMachineName());
  user.setCreatedOn(LocalDateTime.now());
  user.setUpdatedBy(LocalHost.getMachineName());
  user.setUpdatedOn(LocalDateTime.now());

  LogUtil.info(LogBuilder.init(CATEGORY, logMethodName)
          .setFilter(user.getUsername())
          .setMessage("准备入库" + JsonUtil.toJsonString(user)).build());

  return userDao.insertSelective(user) > 0;
}
```
