# Dependency Injection

Two type of dependency injections are there.
**Constructor-based dependency injection** :+1: Constructor-based DI is accomplished when the container invokes a class constructor with a number of arguments, each representing a dependency on the other class.
Reference
 * [Constructor-based dependency injection](https://www.tutorialspoint.com/spring/constructor_based_dependency_injection.htm)

**Setter-based dependency injection** Setter-based DI is accomplished by the container calling setter methods on your beans after invoking a no-argument constructor or no-argument static factory method to instantiate your bean.
* [Setter-based dependency injection](https://www.tutorialspoint.com/spring/setter_based_dependency_injection.htm)

### [Injecting Inner Beans](https://www.tutorialspoint.com/spring/spring_injecting_inner_beans.htm)
As you know Java inner classes are defined within the scope of other classes, similarly, inner beans are beans that are defined within the scope of another bean. Thus, a <bean/> element inside the <property/> or <constructor-arg/> elements is called inner bean and it is shown below.

### [Injection Collection](https://www.tutorialspoint.com/spring/spring_injecting_collection.htm)