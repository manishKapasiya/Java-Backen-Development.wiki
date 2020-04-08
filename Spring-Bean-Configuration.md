## XML Based
* The XML file is usually placed in the project directory under src/main/resources/spring.
* beans, context, util, aop, jdbc, jee, jms, mvc, security
* spring-beans.xsd file, you will see that the version
* org.springframework.context.ApplicationContext, is the central interface for providing configuration for a Spring application.

//creating the context
(1)ApplicationContext context = new ClassPathXmlApplicationContext
                 ("classpath:spring/application-cfg-prod.xml");
// Get the bean to use to invoke the service
(2)DetectiveService detectiveService =
    (DetectiveService)context.get("simpleDetectiveService");

## The Annotations
![Annotations](https://github.com/manishKapasiya/Java-Backen-Development/blob/master/336364_2_En_2_Fig12_HTML.jpg)

* Annotations that appear only in (and on) classes annotated with @Configuration are infrastructure specific; they define the configuration resources, the components, and their scope.
* Behavioral annotations are annotations that define behavior of a bean.


