1. in pom.xml add the following dependency node:  
    recommend using the latest version
    ```xml
    <dependency>
      <groupId>win.zqxu.shiro</groupId>
      <artifactId>shiro-oltu-web</artifactId>
      <version>x.x.x.x</version>
    </dependency>
    ```

2. in web.xml add shiro listener and filter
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

3. in shiro.ini, add following settings, __change properties to actual value__
   ```
   [main]
   # use extended Class to provide more user attributes
   oAuthRealm = win.zqxu.shiro.oltu.client.OAuthAuthorizeRealm
   # change below properties to real value
   oAuthRealm.tokenURI = https://server/path_to/token
   oAuthRealm.clientId = xxxx
   oAuthRealm.clientSecret = xxxx
   # unmark below two properties to set user default roles and permissions
   # please read Shiro documentation
   #oAuthRealm.defaultRoles = default roles
   #oAuthRealm.defaultPermissions = default permissions

   # filter to get authorization code and call realm to login
   oAuthFilter = win.zqxu.shiro.oltu.web.OAuthAuthenticationFilter
   # verify client request state, must equal to state in loginUrl
   #oAuthFilter.state = client state
   # redirect to error page if login failure
   #oAuthFilter.failureURI = /error.jsp

   # make login url builder
   loginUrlBuilder = win.zqxu.shiro.oltu.web.OAuthLoginUrlBuilder
   loginUrlBuilder.authorizeURI = https://server/path_to/authorize
   loginUrlBuilder.clientId = xxxx
   # client request scopes
   #loginUrlBuilder.scopes = scope1,scope2,...
   # client request state, muse equal to oAuthFilter.state upstair
   #loginUrlBuilder.state = client state
   # callback uri to oAuthFilter
   loginUrlBuilder.callbackURI = http://this_site/shiro-oauth
   # use login url builder to generate login url, or you can
   # input whole login url here instead of use login url builder
   shiro.loginUrl = $loginUrlBuilder

   [urls]
   # callback uri for oAuthFilter
   /shiro-oauth = oAuthFilter
   # protect some resources and ask user login first
   /account/** = authc
   # other resources would be accessed by anonymous
   /** = anon
   ```

4. create an index.jsp under path _/src/main/webapp/account_ and add below line in its body
   ```jsp
     Access Token: <% out.print(SecurityUtils.getSubject().getPrincipal()); %>
   ```

5. run the application and access http://path_to_project/account using browser
