###  框架整体描述
框架使用Spring Boot和JWT实现基于Token的用户认证，框架环境包括：
 - Spring Boot： Bean容器和后端框架，提供REST服务
 - JWT：替代Session进行用户认证
 - 使用JPA持久层统一API进行数据访问和操作， 底层使用HIbernate ORM框架
 - 数据库使用MySQL

项目的初始化参见：
[\[Spring Boot系列\]1. 项目搭建之一](https://blog.csdn.net/oscar999/article/details/101008543)

这里的项目名称是：springbootjwt


### 依赖库导入
需要导入的依赖库有spring-boot-starter-parent本身就设定了默认版本的
以下版本不需要配置：
mysql-connector-java、- MySQL驱动
spring-boot-starter-data-jpa、 JPA
spring-boot-starter-web  Spring Web
开发使用的：
spring-boot-devtools： 开发工具， 修改代码自动更新。
spring-boot-starter-tomcat： 内置Tomcat。
spring-boot-starter-test： 测试依赖库。

当然，以上依赖库如果再设置版本且版本不冲突的话也可以。
对于JWT和springfox-swagger-ui ， Spring Boot的父项目没有处理依赖， 导入需要指定版本号。

### 框架运行机制与实现步骤
1. 提供根据用户名、密码获取JWT Token的接口 “/login”， 这里将该JWT token通过请求头的token属性进行传递。（使用请求头的Authorization属性、或是请求体的处理类同）
在完全的前后端分离框架中，前端服务和后端服务存在不同机器，属于不同域，如果放在Cookie中，存在不同域的问题，所以，还是考虑放在请求头中比较合适。
2. 下次请求带上产生的JWT Token
3. 实现HandlerInterceptor，提供权限认证的拦截器，在处理器调用前获取JWT Token进行验证。
注： 拦截器对获取JWT Token的服务放行
3. 因为是前后端分离框架， 这里只提供后端服务， 这里结合SwaggerUi进行测试。


框架搭建步骤如下：
1. 初始化项目
2. 配置依赖项（参考实际pom.xml）
3. 配置数据库连接信息
application.properties
4. 提供产生JWT的接口
这是的REST地址是/login 
5. 实现HandlerInterceptor接口AuthenticationInterceptor，在preHandle方法中获取请求头的token属性进行验证。
6. 进行拦截器配置InterceptorConfig，放行不需要拦截的请求，比如获取Token的或是Swagger相关的请求


### HandlerInterceptor拦截请求进行用户验证
HandlerInterceptor是Spring提供的处理器拦截器接口。在不修改原处理器逻辑的状况下，添加额外的功能。
在处理器处理之前执行，可以用来处理： 权限检查、Locale修改、Theme修改等共用处理方法。

异步处理使用 AsyncHandlerInterceptor。

HandlerInterceptor与Servlet 过滤器的关系
HandlerInterceptor功能类似Servlet 过滤器，区别在于：
1. HandlerInterceptor是实际处理之前执行，可以阻止实际方法的执行；Servlet 过滤器可以在前后执行
2. HandlerInterceptor实在Spring应用上下文配置，Servlet 过滤器需要配置在web.xml中。
接口方法：
1.` preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)`
在HandlerMapping找到处理器之后，HandlerAdapter调用处理器之前执行
2.

```
postHandle(HttpServletRequest request, HttpServletResponse response, Object handler,
			@Nullable ModelAndView modelAndView)
```

HandlerAdapter调用实际处理器之后，DispatcherServlet渲染视图之前执行
3.

```
afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler,
			@Nullable Exception ex) 
```

视图渲染之后执行
