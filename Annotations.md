# Annotations

Here are the annotations 

**1. @Required** The **@Required** annotation applies to bean property setter methods and it indicates that the affected bean property must be populated in XML configuration file at configuration time. Otherwise, the container throws a BeanInitializationException exception.
[Required Annotation](https://www.tutorialspoint.com/spring/spring_required_annotation.htm)

**2. @Autowired**
The **@Autowired** annotation provides more fine-grained control over where and how autowiring should be accomplished. The **@Autowired** annotation can be used to autowire bean on the setter method just like @Required annotation, constructor, a property or methods with arbitrary names and/or multiple arguments.

[Autowired Annotation](https://www.tutorialspoint.com/spring/spring_autowired_annotation.htm)

**3. @Qualifier** You can use the @Qualifier annotation along with @Autowired to remove the confusion by specifying which exact bean will be wired. Following is an example to show the use of @Qualifier annotation.

[Qualifier Annotation](https://www.tutorialspoint.com/spring/spring_qualifier_annotation.htm)