In-Memory is the easiest way to implement authentication in Spring Security, but it doesn't really have any value outside of experiments, prototypes or maybe testing. Production systems usually rely either on a database, an LDAP server or any other specific resource to store the users information.

This page assumes your application already starts a basic Spring context.

## Java Config

The easiest way to configure authentication is through the `void configure(AuthenticationManagerBuilder auth)` method (available by extending `GlobalMethodSecurityConfiguration`).

``` java
@Override
protected void configure(AuthenticationManagerBuilder auth) throws Exception {
    /* ... */

    auth.inMemoryAuthentication()
        .withUser("memdemo").password("secret").roles("USER").and()
        .withUser("memadmin").password("53cr37").roles("ADMIN");

    /* ... */
}
```

Refer to [SecurityConfiguration](../../blob/master/src/main/java/com/iampfac/howto/spring/security/config/SecurityConfiguration.java) for a working example.