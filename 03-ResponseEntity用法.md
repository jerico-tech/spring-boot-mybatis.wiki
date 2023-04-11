 作者：jerico
> 时间：2022-03-15 23:51
> Link
	- [Spring MVC中的ResponseEntity和ResponseBody的区别](https://blog.csdn.net/qq_36582604/article/details/80520937)
	- [ResponseEntity (Spring Framework 5.3.16 API)](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html)
	- [ResponseEntity的返回值用法](https://juejin.cn/post/6927455740265250830)
	- [ResponseEntity和@ResponseBody以及@ResponseStatus区别](https://www.jdon.com/springboot/responseentity.html)
	- [Using ResponseEntity in Spring](https://technicalsand.com/using-responseentity-in-spring/)
	- [Spring Boot ResponseEntity](https://geek-docs.com/spring-boot/spring-boot-tutorials/responseentity.html)
	- [使用spring ResponseEntity处理http响应](https://blog.csdn.net/neweastsun/article/details/81142870)
	- [Using Spring ResponseEntity to Manipulate the HTTP Response](https://www.baeldung.com/spring-response-entity)
	- [Spring ResponseEntity、ResponseBody、ResonseStatus](https://programmertoday.com/spring-responseentity-responsebody-resonsestatus/)
	- [Custom JSON Response with ResponseEntity in Spring Boot](https://medium.com/codestorm/custom-json-response-with-responseentity-in-spring-boot-b09e87ab1f0a)
	- [Spring MVC用ResponseEntity返回可实现更强大的功能](https://cloud.tencent.com/developer/article/1846237)

# 概述
**ResponseEntity**_表示一个 HTTP 响应，包括 Spring RESTful API 中的 headers、body 和 status_。@ResponseBody 将返回值放入 API 的响应正文（body）中，而**ResponseEntity**还允许我们添加标头和状态代码。
ResponseEntity的优先级高于@ResponseBody。在不是ResponseEntity的情况下才去检查有没有@ResponseBody注解。**如果响应类型是ResponseEntity可以不写@ResponseBody注解，写了也没有关系。**
ResponseEntity 是在 org.springframework.http.HttpEntity 的基础上添加了http status code(http状态码)，用于RestTemplate以及@Controller的HandlerMethod。**它在Controoler中或者用于服务端响应时，作用是和@ResponseStatus与@ResponseBody结合起来的功能一样的。用于RestTemplate时，它是接收服务端返回的http status code 和 reason的。**

简单粗暴的讲：
@ResponseBody可以直接返回Json结果，
@ResponseEntity不仅可以返回json结果，还可以定义返回的HttpHeaders和HttpStatus
# Controller中使用ResponseEntity
### 方式一：不使用ResponseEntity
一个获取用户信息的Spring MVC接口通常我们直接返回实体即可（配合`@RestController`）:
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
![](https://s2.loli.net/2022/03/19/hnG6Ls9MKCSurNT.png)

### 方式二：ResponseEntity封装具体对象，使用其静态方法
等同于使用`ResponseEntity`作为控制器接口的返回值:
```java
/**  
 * 根据查询参数id返回用户信息，演示responseEntity  
 * @param id 用户id  
 * @return 用户对象的封装对象  
 */  
@GetMapping  
public ResponseEntity<UserEntity> getUserById(@RequestParam int id) {  
    return ResponseEntity.ok(userService.getUser(id));  
}
    @GetMapping("/userinfo")
    public ResponseEntity<User> user() {
        User user = new User();
        user.setUsername("felord.cn");
        return ResponseEntity.ok(user);
    }
````
![](https://s2.loli.net/2022/03/19/uST4pEe39RlHsng.png)
但是使用`ResponseEntity`时我们可以做更多事情。
##### **自定义响应码**
上面的`ResponseEntity.ok`已经包含了返回`200`**Http**响应码，我们还可以通过`ResponseEntity.status(HttpStatus|int)`来自定义返回的响应码。
##### **自定义响应体**
放置响应的响应体，通常就是我们接口的数据，这里是一个例子：
```java
ResponseEntity.status(HttpStatus.OK)
               .body(Object)
```
##### **响应头**
通常我们指定**Spring MVC**接口的响应头是通过`@RequestMapping`和其**Restful**系列注解中的`header()`、`consumes`、`produces()`这几个属性设置。如果你使用了`ResponseEntity`，可以通过链式调用来设置：
```java
ResponseEntity.status(HttpStatus.OK)
               .allow(HttpMethod.GET)
               .contentType(MediaType.APPLICATION_JSON)
               .contentLength(1048576)
               .header("My-Header","felord.cn")
               .build();
```
所有的标准请求头都有对应的设置方法，你也可以通过`header(String headerName, String... headerValues)`设置自定义请求头。

### 方式三：创建ResponseUtil类
统一创建ResponseUtil类，定义实现response的方法如下：
```java
public class ResponseUtil {  
    public static ResponseEntity<Object> response(String message, HttpStatus status, Object object) {  
        Map<String, Object> map = new HashMap<>();  
 map.put("message", message);  
 map.put("status", status);  
 map.put("data", object);  
 return new ResponseEntity<>(map, HttpStatus.OK);  
 }  
}
```
在controller的方法中使用该工具类中的方法，返回响应，为了能够清晰的看出map中的status和http响应码对比，我们故意把status的值置为CREATED，如下所示：
```java 
@GetMapping  
public ResponseEntity<Object> getUserById(@RequestParam int id) {  
 return ResponseUtil.response("Success", HttpStatus.CREATED, userService.getUser(id));  
 }
```
![](https://s2.loli.net/2022/03/20/YoIDHNd4X8Zr3xE.png)
我们可以清晰的看到，我们定义的map结构是在http的body中，属于body内部自己的响应格式封装。
### 方式四


### 方式五


### 方式六