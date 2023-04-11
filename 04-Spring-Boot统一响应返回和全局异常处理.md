 作者：jerico
> 时间：2022-03-20 11:00
> 
# 参考链接
[SpringBoot 如何统一后端返回格式？老鸟们都是这样玩的！](https://blog.51cto.com/u_15323393/3289327)
[# SpringBoot统一接口返回和全局异常处理](https://juejin.cn/post/7002926832160866318)
[SpringBoot统一接口返回和全局异常处理](https://blog.csdn.net/qq_47183158/article/details/123440041)
[Spring Boot全局异常捕获与统一返回类型](https://juejin.cn/post/6993690523726774279#heading-2)
[Springboot-后端统一返回接口+统一异常处理+后端参数校验](https://juejin.cn/post/6872226869605826573)
[SpringBoot统一接口返回和全局异常处理，大佬们怎么玩](http://blog.itpub.net/70000430/viewspace-2786302/)
[SpringBoot-23-全局异常机制+RESTful统一规范](https://blog.csdn.net/zhoubangbang1/article/details/123365595)
[SpringBoot 全局异常处理+Rest接口返回统一数据格式](https://www.cfanz.cn/mobile/resource/detail/rwxjXPgyqWQKY)
[Spring Boot 2.X REST 风格全局异常处理](https://blog.csdn.net/Mrqiang9001/article/details/103351308)
[# ResponseBodyAdvice，统一拦截接口返回数据，Controller返回String时异常](https://juszoe.github.io/views/spring-boot/ResponseBodyAdvice%E5%BC%82%E5%B8%B8.html#%E9%97%AE%E9%A2%98)
[ResponseBodyAdvice如何处理返回值是字符串的问题](https://www.cnblogs.com/caozx/p/13329468.html)
# 概述
本文主要讲解在基于SpringBoot前后端分离开发模式下，如何友好的返回统一的标准格式以及如何优雅的处理全局异常。

异常是程序的一部分，在系统运行时可能由于各种问题而抛出异常。一份规范、简洁的程序代码需要有一套合理的异常处理机制，在同一个项目中使用统一的异常处理，能够极大地方便问题的排查、接口的对接以及提升用户体验。

通常在业务代码中写一堆的`try...catch`去捕捉异常。但是这样做，十分影响代码的可读性，并且也十分的繁琐。因此需要一种统一的方法处理这些异常。

Restful API中的异常Exception处理有两个基本要求：需要明确业务意义的错误消息及状态码。良好的错误消息能够让API客户端纠正错误。
学完本文后，我们不用在每个接口单独捕获异常，也不用在每个接口都要组装一遍返回参数了。如下图所示：
![](https://s2.loli.net/2022/03/20/evBqayfkoIhC9GX.png)


# 统一响应返回
### 为什么要对Spring Boot返回统一的标准格式
默认情况下，spring boot常见的返回格式有以下三种：
##### 第一种：返回String
```java 
@GetMapping("/hello")
public String hello(){
  return "hello,world!";
}
```
调用该接口的返回值如下：
```String
hello world!
```
##### 第二种：返回自定义业务对象
```java 
@GetMapping("/aniaml")
public Aniaml getAniaml(){
  Aniaml aniaml = new Aniaml(1,"pig");
  return aniaml;
}
```
调用该接口的返回值如下：
```json
{
  "id": 1,
  "name": "pig"
}
```
##### 第三种：接口异常返回
```java 
@GetMapping("/error")
public int error(){
    int i = 9/0;
    return i;
}
```
调用该接口的返回值如下：
```json
{
  "timestamp": "2021-07-08T08:05:15.423+00:00",
  "status": 500,
  "error": "Internal Server Error",
  "path": "/wrong"
}
```
基于以上种种情况，如果你和前端开发人员联调接口他们就会很懵逼，由于我们没有给他一个统一的格式，前端人员不知道如何处理返回值。

还有甚者，有的同学比如小张喜欢对结果进行封装，他使用了Result对象，小王也喜欢对结果进行包装，但是他却使用的是Response对象，当出现这种情况时我相信前端人员一定会抓狂的。

所以我们项目中是需要定义一个统一的标准返回格式的。
### 设计与定义Restful API返回格式
一个标准的返回格式至少包含3部分：
- code 状态码：由后端统一定义各种返回结果的业务状态码；
- message 描述：本次接口调用的结果描述；
- data 数据：本次返回的数据。
当然也可按需加入其它扩展值，比如时间戳（接口的调用时间）等。
在工程的util包下创建ResponseDTO作为统一的响应类，如下：
```java
/**  
 * 全局统一响应类.这里根据个人实际情况可以按照如下两种方式选择其一即可。  
 * 方式一：该类作为整个系统服务的统一响应类（成功或者失败），成功时业务实体对象放在data中，失败时把详细的错误信息放入data中；  
 * 方式二：该类仅作为错误响应类，成功时直接返回业务实体对象，不再使用该类封装一层。  
 * @param <T>  
 */  
@Data
public class ResponseDTO<T> {  
    // 业务状态码/错误码等，而非http状态码  
 private String code;  
 // 响应消息，页面可展示用户可理解的成功/错误消息  
 private String message;  
 // 成功的响应内容/错误详细内容方便定位问题  
 private T data;  
}
```
### 定义状态码枚举
创建接口响应的业务状态码枚举类，本文仅列出两个示例，平时按照需要补充即可。如下：
```java
/**  
 * 定义常用业务状态码  
 */  
public enum ResponseCodeEnum {  
    SUCCESS(200, "Success"),  
    ID_NOT_NULL(40001, "id can not be empty!");  
  
 /**  
 * 自定义状态码  
 */  
 private final int code;  
  
 /**  
 * 自定义描述  
 */  
 private final String message;  
  
 ResponseCodeEnum(int code, String message) {  
        this.code = code;  
 this.message = message;  
 }  
  
    public int getCode() {  
        return code;  
 }  
  
    public String getMessage() {  
        return message;  
 }  
}
```
### 封装响应
创建ResponseUtil类用来封装接口响应，当然也可以省去该类，把响应方法写在ResponseDTO类中。
```java
package com.jerico.springboot.mybatis.util;  
  
import org.springframework.http.HttpStatus;  
import org.springframework.http.ResponseEntity;  
  
import java.util.HashMap;  
import java.util.Map;  
  
public class ResponseUtil {  
    public static ResponseEntity<Object> response(String message, HttpStatus status, Object object) {  
        Map<String, Object> map = new HashMap<>();  
		 map.put("message", message);  
		 map.put("status", status);  
		 map.put("data", object);  
		 return new ResponseEntity<>(map, HttpStatus.OK);  
	}  
  
    public static <T> ResponseDTO<T> success(T data) {  
        ResponseDTO responseDTO = new ResponseDTO();  
		 responseDTO.setCode(ResponseCodeEnum.SUCCESS.getCode());  
		 responseDTO.setMessage(ResponseCodeEnum.SUCCESS.getMessage());  
		 responseDTO.setData(data);  
		 return responseDTO;  
	 }  
  
    public static <T> ResponseDTO<T> fail(int code, String message, T data) {  
        ResponseDTO responseDTO = new ResponseDTO();  
		 responseDTO.setCode(code);  
		 responseDTO.setMessage(message);  
		 responseDTO.setData(data);  
		 return responseDTO;  
	 }  
}
```
### 写个controller接口验证
在工程中新建exception包，并在其下新建GlobalExceptionHandler类，务必要加@RestControllerAdvice注解，如下：
```java
/**  
 * 用户单个与批量接口，演示Controller代码如何写，并演示ResponseEntity的一种使用方式。  
 */  
@RestController  
@RequestMapping("/api/v1/users")  
public class UserController {  
    @Autowired  
	private UserService userService;
	 /**  
	 * 根据名称查询用户  
	 */  
	@GetMapping("/name")  
	public ResponseDTO<UserEntity> getUserByName(@RequestParam String name) {  
	    return ResponseUtil.success(userService.getUserByName(name));  
	}
}
```
响应如下：
![](https://s2.loli.net/2022/03/20/sX9ECHRrOwlFcNY.png)
到此，这样确实已经实现了我们想要的结果，我在很多项目中看到的都是这种写法，ResponseUtil.success()对返回结果进行包装后返回给前端。
**那么这样做有没有什么弊端呢？**
最大的弊端就是我们后面每写一个接口都需要调用ResponseUtil.success()这行代码对结果进行包装，重复劳动，浪费体力；所以接下来我们看下另一种高级实现方式。
### 高级实现方式
借助SpringBoot提供的ResponseBodyAdvice接口来统一处理响应体，用ResponseUtil.success静态方法包装，在API接口定义使用时就可以直接返回原始类型。
> ResponseBodyAdvice的作用：拦截Controller方法的返回值，统一处理返回值/响应体，一般用来统一返回格式，加解密，签名等等。

我们只需要创建一个类实现ResponseBodyAdvice接口的方法即可：
```java
package com.jerico.springboot.mybatis.util;  
  
import org.springframework.core.MethodParameter;  
import org.springframework.http.MediaType;  
import org.springframework.http.converter.HttpMessageConverter;  
import org.springframework.http.server.ServerHttpRequest;  
import org.springframework.http.server.ServerHttpResponse;  
import org.springframework.web.bind.annotation.RestControllerAdvice;  
import org.springframework.web.servlet.mvc.method.annotation.ResponseBodyAdvice;  
  
/**  
 * 统一处理响应体，用ResponseUtil.success静态方法包装，  
 * 在API接口使用时就可以直接返回原始类型.  
 */@RestControllerAdvice  
public class ResponseAdvice implements ResponseBodyAdvice<Object> {  
  
    /**  
 * 是否支持advice功能  
 * @param returnType  
 * @param converterType  
 * @return true 支持，false 不支持  
 */  
 @Override  
 public boolean supports(MethodParameter returnType, Class<? extends HttpMessageConverter<?>> converterType) {  
        return true;  
 }  
  
    /**  
 * 对返回的数据进行处理  
 */  
 @Override  
 public Object beforeBodyWrite(Object body, MethodParameter returnType, MediaType selectedContentType, Class<? extends HttpMessageConverter<?>> selectedConverterType, ServerHttpRequest request, ServerHttpResponse response) {  
        // 正常响应则返回ResponseUtil中方法包装响应类；异常响应会走到全局异常处理(当然在未写全局异常捕获与处理时，异常也会走到这里)。  
 // 如果响应体是ResponseDTO包装后的，就可以直接返回  
 if (body instanceof ResponseDTO) {  
            return body;  
 }  
        // 正常响应体则返回ResponseDTO包装的code+message+data的消息体  
 return ResponseUtil.success(body);  
 }  
}
```
需要注意的两个地方：
1. @RestControllerAdvice注解。@RestControllerAdvice是@RestController注解的增强，可以实现三个方面的功能：
	- 全局异常处理
	- 全局数据绑定
	- 全局数据预处理
2. beforeBodyWrite方法的实现，我们使用ResponseUtil.success(body)统一包装响应体，在controller接口返回值可以直接写原始业务对象类；
写个controller接口验证
```java
/**  
 * 根据id查询用户  
 * @param id 用户id  
 * @return 用户对象  
 */  
@GetMapping("/{id}")  
public UserEntity getUser(@PathVariable("id") int id) {  
    return userService.getUser(id);  
}
```
响应如下：
![](https://s2.loli.net/2022/03/20/wSQqKDoe9JlOfvR.png)
经过上面的处理我们就再也不需要通过ResponseUtil.success()来进行转换了，**直接返回原始数据格式**，SpringBoot自动帮我们实现包装类的封装。
### 匹配到错误的HttpMessageConverter
此时有个问题：如果接口返回的是`String`，就会抛出如下异常：
```
class com.jerico.springboot.mybatis.util.ResponseDTO cannot be cast to class java.lang.String (com.jerico.springboot.mybatis.util.ResponseDTO is in unnamed module of loader 'app'; java.lang.String is in module java.base of loader 'bootstrap')
```
当Controller返回String时，选择了`StringMessageConverter`来处理，此类型只接受String返回类型，由于在`ResultResponseAdvice`中将String转化为Result类型，因此会将Result类型强制转为String，自然会发生异常。
最好的方式就是重写StringMessageConverter方法，让他可以解决ResonseResult类型的转化。另一种方法则是修改`ResultResponseAdvice`，避免将String转化为Result类型。
```java 
if (body instanceof String) {  
    ObjectMapper objectMapper = new ObjectMapper();  
 try {  
        return objectMapper.writeValueAsString(ResponseUtil.success(body));  
 } catch (JsonProcessingException e) {  
        return "";  
 }  
}
```
另外还有个问题，由于我们没对Controller的异常进行处理，当我们调用的方法一旦出现异常，就会出现问题，比如下面这个接口：
```java
    @GetMapping("/exception")  
    public int exception() {  
        int i = 9/0;  
	 return i;  
 }
```
访问该方法发现（如果把` @GetMapping("/exception")`改为` @GetMapping("/error")`，会有一个怪现象出现，出现异常不会进入beforeBodyWrite方法），返回的结果为：
![](https://s2.loli.net/2022/03/20/PQFMyst6HR4u2Xv.png)
这显然不是我们想要的结果，接口都报错了还返回操作成功的响应码，前端看了会打人的。

别急，接下来我们进入第二个议题，如何优雅的处理全局异常。接下来我们看如何优雅的处理全局异常。
# 全局异常处理
### 为什么需要全局异常处理
全局异常处理的好处：
- 异常错误码等统一维护；
- 不用手写try…catch，避免一些重复代码，由全局异常处理器统一捕获；
- 对于自定义异常，只能通过全局异常处理器来处理；
- 当我们引入Validator参数校验器的时候，参数校验不通过会抛出异常，此时是无法用try...catch捕获的，只能使用全局异常处理器。
对于 Spring Boot 的应用来说，全局异常处理是必要的，对于发生的异常按照统一风格的 JSON 样式返回给前端，方便前端对于 API 接口异常的处理和对问题的追踪。如果所有的@RestController的方法都加上try-catch捕捉异常和处理异常，会显得代码异常臃肿，也花费了更多的时间。
另外，Spring Boot 自带的错误异常处理不一定符合我们实际开发。如用户名或密码错误的时候，返回如下格式：
```
{
    "timestamp": "2020-04-15T16:44:25.414+0000",
    "status": 403,
    "error": "Forbidden",
    "message": "Access Denied",
    "path": "/api/user/login"
}
```
### 全局异常处理实现
在工程中新建exception包，并在其下创建`GlobalExceptionHandler`类如下：
```java
/**  
 * 全局异常处理类  
 */  
@Slf4j  
@RestControllerAdvice  
public class GlobalExceptionHandler {  
    /**  
 * 默认全局异常处理。  
 * @param e the e  
 * @return ResultData  
 */ @ExceptionHandler(Exception.class)  
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)  
    public ResponseDTO<Object> exception(Exception e) {  
        log.error("全局异常信息 ex={}", e.getMessage(), e);  
		 return ResponseUtil.fail(ResponseCodeEnum.INTERNAL_SERVER_ERROR.getCode(), e.getMessage(),e);  
 }  
}
```
有三个细节需要说明一下：
1. `@RestControllerAdvice`：等于 `@ResponseBody` + `@ControllerAdvice`，`@ControllerAdvice` 是 Spring 增强的 Controller 控制器，用于定义`@ExceptionHandler`，`@InitBinder`和`@ModelAttribute`方法。
2. `@ExceptionHandler`：统一处理某一类异常，从而减少代码重复率和复杂度，比如要获取自定义异常可以@ExceptionHandler(BusinessException.class)。捕获到的异常交由该注解的方法处理。**如果是注解在 `@Controller` 中，仅仅会当前类中生效，而注解在 `@ControllerAdvice` 或`@RestControllerAdvice`则是全局有效的。**
3. `@ResponseStatus`：指定客户端收到的http状态码。
### 写个接口验证
```java
@GetMapping("/error")  
public int error() {  
    throw new ArithmeticException();  
}
```
接口返回如下：
![](https://s2.loli.net/2022/03/20/eaubZTAzKGUFSxQ.png)
但是当我们同时启用统一标准格式封装功能ResponseAdvice和GlobalExceptionHandler全局异常处理器时，会是怎样的效果呢？我们断点跟踪知道访问接口，会先走到全局异常处理，然后再走到统一响应封装处理。
### 自定义异常
比如我们在这里定义一个参数错误的异常。
```java
package com.jerico.springboot.mybatis.exception;  
  
import lombok.Data;  
  
@Data  
public class ParamErrorException extends RuntimeException {  
    protected int code;  
 protected String message;  
  
 public ParamErrorException(){  
  
    }  
    public ParamErrorException(Integer code, String message) {  
        this.code = code;  
 this.message = message;  
 }  
}
```
需要对该异常进行拦截处理，就在`GlobalExceptionHandler`新增一个方法，使用 `@ExceptionHandler`注解修饰，注解参数为目标异常类型。如下
```java 
package com.jerico.springboot.mybatis.exception;  
  
import com.jerico.springboot.mybatis.util.ResponseCodeEnum;  
import com.jerico.springboot.mybatis.util.ResponseDTO;  
import com.jerico.springboot.mybatis.util.ResponseUtil;  
import lombok.extern.slf4j.Slf4j;  
import org.springframework.http.HttpStatus;  
import org.springframework.web.bind.annotation.ExceptionHandler;  
import org.springframework.web.bind.annotation.ResponseStatus;  
import org.springframework.web.bind.annotation.RestControllerAdvice;  
  
/**  
 * 全局异常处理类，只要是代码运行过程中有异常就会进行捕获  
 */  
@Slf4j  
@RestControllerAdvice  
public class GlobalExceptionHandler {  
    /**  
 * 默认全局异常处理。  
 * @param e the e  
 * @return ResponseDTO  
 */ @ExceptionHandler(Exception.class)  
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)  
    public ResponseDTO<Object> exception(Exception e) {  
        log.error("全局异常信息 ex={}", e.getMessage(), e);  
 return ResponseUtil.fail(ResponseCodeEnum.INTERNAL_SERVER_ERROR.getCode(), e.getMessage(), e);  
 }  
  
    /**  
 * 自定义参数异常处理方法  
 * @param e 自定义参数异常  
 * @return 响应  
 */  
 @ExceptionHandler(value = ParamErrorException.class)  
    @ResponseStatus(HttpStatus.BAD_REQUEST)  
    public ResponseDTO<Object> paramErrorExceptionHandler(ParamErrorException e) {  
        log.error("自定义参数异常信息 ex={}", e.getMessage(), e);  
 return ResponseUtil.fail(e.getCode(), e.getMessage(), e);  
 }  
}
```
写个接口进行模拟异常验证，我们可以看到在controller中我们直接把异常抛出即可：
```java 
/**  
 * 添加用户  
 * @param userEntity 用户对象  
 * @return 用户对象（含主键）  
 */  
@PostMapping  
public UserEntity saveUser(@RequestBody UserEntity userEntity) {  
    if (userEntity.getName() == null) {  
        throw new ParamErrorException(ResponseCodeEnum.NAME_NOT_NULL.getCode(), ResponseCodeEnum.NAME_NOT_NULL.getMessage());  
 }  
    userService.saveUser(userEntity);  
 return userEntity;  
}
```
结果如下：
![](https://s2.loli.net/2022/03/20/pkCtyaBmHbgX9GJ.png)



### 特殊异常404
默认情况下，SpringBoot是不会抛出404异常的，所以**@ControllerAdvice**也不能捕获到404异常。我们可以通过以下配置来让这个注解能捕获到404异常。

```java
spring.mvc.throw-exception-if-no-handler-found=true
spring.resources.add-mappings=false
```

 其中第一句是表示：当发现404异常时直接抛出异常。第二句关闭默认的静态资源路径映射。这样404错误也能被捕获到，但是这个配置会让你的**静态资源访问出现问题**，也就是不适合前后端不分离的情况。  
 但是我们可以加上如下配置，就能正常访问静态资源了。

```java
@Configuration
public class ResourceConfig implements WebMvcConfigurer {
    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        //可以访问localhost:8095/static/images/image.jpg
        registry.addResourceHandler("/static/**").addResourceLocations("classpath:/static/");
    }
}
```

