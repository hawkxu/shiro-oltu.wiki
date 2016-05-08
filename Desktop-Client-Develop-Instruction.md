1. in pom.xml add the following dependency node:  
    recommend using the latest version
    ```xml
    <dependency>
      <groupId>win.zqxu.shiro</groupId>
      <artifactId>shiro-oltu-client</artifactId>
      <version>x.x.x.x</version>
    </dependency>
    ```

2. using HttpClient to finish HTTP login on server  
   ```java
   CloseableHttpClient client = HttpClients.custom().setRedirectStrategy(
       new LaxRedirectStrategy()).build();
   HttpPost login = new HttpPost("<server login page url>");
   List<NameValuePair> params = new ArrayList<NameValuePair>();
   params.add(new BasicNameValuePair("username", "root"));
   params.add(new BasicNameValuePair("password", "secret"));
   login.setEntity(new UrlEncodedFormEntity(params));
   client.execute(login).close(); // Suppose login will be successful
   ```

3. get OAuth authorization code from server using the HttpClient object in previous step.
   ```java
   OAuthAuthzRequester oAuthz = new OAuthAuthzRequester();
   oAuthz.setAuthorizeURI("<server OAuth authorize url>");
   oAuthz.setClientId("test_client");
   // the OAuthClientToken object contains authorization code
   OAuthClientToken token = oAuthz.authorize(client);
   ```

4. build OAuthAuthorizeRealm object for Shiro use. you may want to use extended Realm Class here.
   ```java
   // extends OAuthAuthorizeRealm to provide more user attributes
   OAuthAuthorizeRealm realm = new OAuthAuthorizeRealm();
   realm.setClientId("test_client");
   realm.setClientSecret("test_secret");
   realm.setTokenURI("<server OAuth token url>");
   SecurityUtils.setSecurityManager(new DefaultSecurityManager(realm));
   Subject subject = SecurityUtils.getSubject();
   subject.login(token);
   ```

5. get some resource from server. the client would do this step many times.
   ```java
   // get access token from Shiro subject
   Map<?, ?> attrs = subject.getPrincipals().oneByType(Map.class);
   String accessToken = (String) attrs.get(OAuth.OAUTH_ACCESS_TOKEN);
   // provide some params for resource
   Map<String, String> resParams = new HashMap<String, String>();
   resParams.put("res_param1", "param data");
   // get resource response body using OAuthResRequester
   String body = new OAuthResRequester(accessToken)
       .post("<server OAuth resource url>", resParams);
   ```