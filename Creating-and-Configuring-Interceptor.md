## STEPS TO CREATE INTERCEPTORS

1. Clone the git repository for open-saber

2. Create a new interceptor class in [registry-interceptor](https://github.com/project-sunbird/open-saber/blob/master/java/registry-interceptor) package

3. This class should implement Spring framework's [HandlerInterceptor](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/servlet/HandlerInterceptor.html) interface and override the preHandle, postHandle and afterCompletion on need basis

4. This class can also extend the [BaseRequestHandler](https://github.com/project-sunbird/open-saber/blob/master/java/registry-interceptor/src/main/java/io/opensaber/registry/interceptor/handler/BaseRequestHandler.java) or [BaseResponseHandler](https://github.com/project-sunbird/open-saber/blob/master/java/registry-interceptor/src/main/java/io/opensaber/registry/interceptor/handler/BaseResponseHandler.java) to manage requests and response

5. In order to use the middleware within this interceptor, we can modify the [pom.xml](https://github.com/project-sunbird/open-saber/blob/master/java/registry-interceptor/pom.xml) in this package to include the dependency

## STEPS TO CONFIGURE INTERCEPTORS

1. Configuration for the interceptor can be added in [InterceptorConfiguration](https://github.com/project-sunbird/open-saber/blob/master/java/registry/src/main/java/io/opensaber/registry/config/InterceptorConfiguration.java) class
 
2. While adding this configuration, the route needs to be specified, if not, it would apply to all routes