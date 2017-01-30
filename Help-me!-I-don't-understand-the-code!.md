#What does this line mean?
A dictionary for everything confusing in our spring app

###Confusing files
[build.gradle](#build.gradle)
[mvc-dispatcher-servlet.xml](#mvc-dispatcher-servlet.xml)
[web.xml](#web.xml)

###build.gradle
Defines your project

* `jettyRun.contextPath`:   root of webapp
* `task wrapper(type: Wrapper)`:  tied to a specific version of gradle, lets you run the gradle app without actually having gradle installed
* `repositories`:   Where gradle looks to find the files for external dependencies
* `dependencies`:   Specifies things required for project compilation.
* `compile`:    The dependencies required to compile the production source of the project(`src`).
* `testCompile`:    The dependencies required to compile the test source of the project(`test`). Also includes `compile` dependencies by default.  
* `apply plugin`:   Basically all of the useful things gradle does (like compile Java) come from plugins, these must be applied in order to be used.


###mvc-dispatcher-servlet.xml
Declare stuff needed for the DispatcherServlet. 

* `beans`:  Java Beans are normal POJOs (Plain Old Java Objects). Spring beans are java beans managed by Spring. Here, they are used to form sort ot the backbone of your application.
* `<context:component-scan base-package="com.thoughtpay"/>` : This tells Spring that it should search the class path for all the classes under com.thoughtpay and scan those classes for spring annotations like @Controller, @Repository, @Service,  @Component. Spring will then register those classes as beans.
* `<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">...</bean>` : Tells spring how to find the view it is looking for. Sp if we're looking for the `helloworld` page, we look for prefix(`/WEB-INF/pages/`) + view name(`helloworld`) + suffix(`.jsp`) = `/WEB-INF/pages/helloworld.jsp`
* `<mvc:annotation-driven />`   : This tells Spring that beans are identified/defined with annotations (like @Controller, @Service) rather than in an xml document. 
* **unknowns**:
    * what all the schema stuff does
   
###web.xml
This is where you define the configuration of your web application. Also defines the dispatcher servlet. The Dispatcher Servlet handles web requests. Every web request has to go through it, and it will dispatch the web request to suitable handlers.


* `display-name`:   A name for the application.
* `servlet`:    A class which responds to a particular type of network request - most commonly an HTTP request. Run in a servlet container (like TomCat).
* `servlet-name`:   Used to match a `servlet` with one or more `servlet-mapping`s-- it's only symbolic, and can be anything you want
* `servlet-class`:  The name of the servlet class
* `load-on-startup`:    This tag specifies that the servlet should be loaded automatically when the web application is started. The value specifies the order in which servlets are loaded (we may hav multiple servlets) (lower numbers are run first)
* `servlet-mapping`:    This tag specifies a the URLs that will trigger that servlet.
* `url-pattern`:    Specifies the types of URLs that will trigger the servlet
* **unknowns**:
    * what all the `xmlns` stuff does and everything in the `web-app` opening tag




