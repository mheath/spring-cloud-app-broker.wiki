# App Broker 2.0 Design Ideas

Fundamentally, App Broker deploys and updates applications and/or service instances within the limitations of the [Open Service Broker API](https://github.com/openservicebrokerapi/servicebroker). These applications and/or services are configured based on a plan and a `parameters` JSON object. Additionally, the only operations available via OSBAPI are: create, update, and delete.

It would be nice if App Broker could build a `manifest.yml` and just do a `cf push` when creating and updating service instances backed by PAS but `manifest.yml` just isn't flexible enough. Spring Cloud Deployer provides a nice generic API for deploying apps to multiple backend but doesn't provide anything to customize how the application(s) are configured based on a user-provided JSON object. Spring Cloud Skipper is good at upgrading an application when it changes but I don't think this is desired behavior for a service broker since a lot of users would get angry if their service instance got upgraded implicitly.

So the core value add of App Broker is providing a deployer that can create, update, and upgrade a set of applications and service instances based solely on a OSABPI plan and a user-provide JSON object provided at provision time and subsequent optional JSON objects for each update request.

## App Broker Deployer

### Rely on SpEL

The [Spring Expression Language](https://docs.spring.io/spring/docs/5.1.x/spring-framework-reference/core.html#expressions) (SpEL) is one of the often overlooked gems of Spring. SpEL was built to making configuring Spring beans using XML more flexible but you shouldn't let this XML legacy cloud your opinion of the awesome things that SpEL can do.

SCDF for PCF recently added rudimentary support for SpEL. The SpEL context is unique to each OSBAPI operation and doesn't rely on the Boot configured SpEL context. This enables making the OSBAPI request available to SpEL expressions. So, instead of using code or a parameter transformer, and application's properties and environment can be dynamic within the configuration. Consider the following example:

```yml
spring.cloud.appbroker.deployments.cloudfoundry.example:
  applications:
    app1:
      memory: (( request.parameters['app1-memory'] ?: "1G" ))
      environment:
        some_property: (( request.parameters['user_provided_property'] ))
        example_url: https://(( request.parameters['server_host_name'] ))
```

In this example, the application's memory can be set by the user but will default to "1G" if the user didn't provide anything. The `some_property` is set by the user. (If the user doesn't provide a value, the expression will evaluate to `null` and `some_property` will not be included in the application's environment. And `example_url` shows how a SpEL expression can be embedded within other text.

This example also uses `((` to indicate the start of a SpEL expression and `))` to indicate the end of the expressions. This can be whatever we choose. SCDF uses \` to start and terminate expressions but this was a bad idea since \` is an unused reserved character in YML requiring expressions to be enclosed in `"` if the expression is the first thing in the YML value.

### SpEL and Routes

One of the pains in SCDF is that Data Flow Server requires a URL to the Skipper server. This could be done easily by making route configuring explicit and using SpEL.

Consider the following example:

```yml
spring.cloud.appbroker.deployments.cloudfoundry.example:
  routes:
    dataflow:
      host: dataflow-(( request.serviceInstanceId ))
    skipper:
      host: skipper-(( request.serviceInstanceId ))
  apps:
    dataflow:
      routes:
      - dataflow
      environment:
        spring.cloud.skipper.url: https://(( routes.skipper.hostname ))
    skipper:
      routes:
      - skipper
```

Making route configuring more explicit would also make it possible to configure default domain behavior. Today, both SCDF and App Broker check if the org has any private domains and default to the first one provided by CAPI. If a private domain is not available, a shared domain is used. If we wanted to make this configurable, it could be done so in the `routes` configuration.

### SpEL and Reactor ###

Basing the App Broker on Reactor makes sense to support asynchronous operations as well as for supporting the Cloud Foundry Java Client. SpEL itself doesn't support Reactor.

However, I have been experimenting with enabling some basic support for `Mono` with great success. For example, if we had `someMono` that is of type `Mono<SomeBean`, the expression `someMono.foo` would produce code equivalent to `someMono.map(v -> v.getFoo()`.

There are some caveats with reactive support in SpEL that would have to be well documented. For example, an expression like `mono.foo ?: "my default"` looks good at first glance but `"my default"` would never be used because `mono.foo` is of type `Mono` and will never be `null`. So even if `foo` doesn't have a value, `"my default"` will still be ignored. You can do something like `mono.foo.defaultIfEmpty("my default")` but the user has to be aware if something is a `Mono` or a discrete value. These kinds of problems can be mitigated by provided a good test harness for testing expression outcomes based on different inputs.

### SpEL and Credential Providers

As I already mentioned in Slack, the `SpringSecurityBasicAuth` is a great idea that turned out to not be very useful in practice.

Consider the following example:

```yml

spring.cloud.appbroker.deployments.cloudfoundry.example:
  credential-providers:
    oauth2Client:
      type: Oauth2Client
      ... # Oauth2 config goes here
    password:
      type: Password
      ... # Password config goes here
  apps:
    server-app:
      ...
      environment:
        oauth2:
          client: (( credentialProviders.oauth2Client.client ))
          secret: (( credentialProviders.oauth2Client.secret ))
        spring.security.user:
          name: user
          password: (( credentialProviders.password.value ))
    client-app:
      ...
      environment:
        server.user:
          name: user
          password: (( credentialProviders.password.value ))
```

I believe this provides the same value that credential providers have today (which is awesome, btw.) With much more flexibility.

### SpEL and Disabling Application Deployment

SCDF has a "task only" mode which disables the Skipper backing application. If an application had a flag indicating if it should be deployed or not, it would be easy to set this with SpEL expression. This would reduce what is now a significant amount of difficult to test code in SCDF down to a simple SpEL expression.

## Separate Deployments from OSBAPI Mapping

Today, App Broker configuration maps OSBAPI services and plans to applications and services. I would like to separate this and I believe that there are some strong arguments for doing so.

Consider the following example:
```yml
spring.cloud.appbroker:
  services:
    small:
      service: awesome-sauce-service
      plan: small
      deployments:
      - name: example-deployment
        configuration:
          appMemory: 1M
          option1: (( complicated SpEL expression goes here ))
    standard:
      service: awesome-sauce-service
      plan: standard
      deployments:
      - name: example-deployment
        configuration:
          appMemory: 1G
          option1: (( even.more.complicated ?: spel.expression + Type(java.lang.Integer).valueOf(request.parameters['here'] ?: 'HERE' ))

  deployments:
    cloudfoundry:
      example-deployment
        apps:
          example-app:
            memory: (( #appMemory ))
            environment:
              option: (( #option1 ))
```

In the above example, the same deployment is used by two plans: `small` and `standard`. Each service/plan configuration references provides configuration for the deployment that can be used within the deploying using SpEL variable expressions.

My primary motivation for making this separation is to enable integration testing of deployments independent of OSBAPI. If App Broker were to provide a way to execute a deployment from tests like:
```java
  DeploymentResult result = appBrokerDeployer.prepareDeployment("example-deployment")
    .variable("appMemory", "256M")
    .variable("option1", "2")
    .executeAndBlock();
  AppAssertion app = assertThat(result).hasApp("example-app").withMemory("256M").environment().contains("options1", "2");
```

Don't get too caught up in the details of the above test. The point is to make testing of deployments super easy so that different scenarios can be tested at the broker's integration testing level instead of at the acceptance testing level.

Also notice that the above deployment example does not include an YAML sequences (aka arrays or lists). I am very strongly of the opinion that sequences should be avoided as much as possible in Spring config because they are hard to override. With the above style of configuration, an integration test could easily override production deployment config with different values. For example, a turtle slow MySQL backing service could be replaced with the credentials for an existing MySQL service instance and the deployment would create a user-provide service instance instead of a normal MySQL service instance.

## Preserving User-provided OSBAPI `parameters`

One of the hard lessons learned on Spring Cloud Data Flow for PCF (SCDF) is that preserving the user-provided `parameters` over time is important and makes everything easier. Rather than trying to update specific environment entries or application properties, SCDF rebuilds everything based on a merged version of all the user-provide JSON objects. This way, if an environment entry gets renamed or removed, upgrades don't have to manually rename the entry and remove it. Instead the old environment gets replaced with the new one.

On SCDF, we can't just merge the JSON object. There's some business logic for different properties. App Broker should provide a simple way for developers to merge existing configuration with new configuration and persist that after a successful deployment for subsequent updates.