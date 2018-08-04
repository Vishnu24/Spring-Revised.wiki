# Spring Bean life Cycle
Spring bean factory is responsible for managing the life cycle of beans created through spring container. The life cycle of beans consist of call back methods which can be categorized broadly in two groups:

* Post initialization call back methods
* Pre destruction call back methods

![Life Cycle](https://howtodoinjava.com/wp-content/uploads/Spring-bean-life-cycle.png)
Spring Bean Life Cycle Callback Methods
* InitializingBean and DisposableBean callback interfaces
* Other Aware interfaces for specific behavior
* Custom init() and destroy() methods in bean configuration file
* @PostConstruct and @PreDestroy annotations