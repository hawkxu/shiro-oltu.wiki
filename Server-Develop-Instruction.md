# Server Develop Instruction

1. in pom.xml add the following dependency node:  
    recommend using the latest version
    ```xml
    <dependency>
      <groupId>win.zqxu.shiro</groupId>
      <artifactId>shiro-oltu-server</artifactId>
      <version>x.x.x.x</version>
    </dependency>
    ```

2. Create a Class implement interface `win.zqxu.shiro.oltu.server.OAuthService` to provide token storage and checking.


3. in web.xml add shiro listener and filter
    ```xml
    <listener>
        <listener-class>org.apache.shiro.web.env.EnvironmentLoaderListener</listener-class>
    </listener>
    <filter>
        <filter-name>ShiroFilter</filter-name>
        <filter-class>org.apache.shiro.web.servlet.ShiroFilter</filter-class>
    </filter>
    <filter-mapping>
        <filter-name>ShiroFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>
    ```

4. in shiro.ini add following shrio-oltu settings:
    ```
    [main]
    ... other shiro settings ...

    oAuthService = <class implemented win.zqxu.shiro.oltu.server.OAuthService>
    oAuthorizeFilter = win.zqxu.shiro.oltu.server.AuthorizeFilter
    oAuthorizeFilter.oAuthService = $oAuthService
    oTokenFilter = win.zqxu.shiro.oltu.server.TokenFilter
    oTokenFilter.oAuthService = $oAuthService
    oResourceFilter = win.zqxu.shiro.oltu.server.ResourceFilter
    oResourceFilter.oAuthService = $oAuthService

    [urls]
    ... other shiro urls ...

    # clients get OAuth authorization code through this url
    # this url must be protected by shiro authentication rule
    /oauth/authorize = authc, oAuthorizeFilter

    # clients get OAuth access token through this url
    # this url should be accessed by shiro anonymous user
    # TokenFilter will check client's authorization code and secrect
    /oauth/token = oTokenFilter

    # protection resources by ResourceFilter
    # these urls should be accessed by shiro anonymous user
    # ResourceFilter protect resources by checking client's access code
    /resources/** = oResourceFilter 
    ```

5. the shiro can using any authentication method as you like, for how to using shiro, please see [shiro documentation](http://shiro.apache.org/documentation.html)