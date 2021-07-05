### What's the difference between @Component, @Repository & @Service annotations in Spring?

1. @Component	generic stereotype for any Spring-managed component
1. @Repository	stereotype for persistence layer
1. @Service	stereotype for service layer
1. @Controller	stereotype for presentation layer (spring-mvc)


For example, DispatcherServlet will look for @RequestMapping on classes that are annotated using @Controller but not with @Component.

@Repository’s not only helping in annotation based configure but also catch Platform-specific exceptions and re-throw them as one of Spring’s unified unchecked exception.

Their only difference comes in their purpose
