*context.xml*

<pre><code><?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">
    <import resource="services.xml"/>
    <import resource="daos.xml"/>
    <bean id="..." class="...">
        <!-- collaborators and configuration for this bean go here -->
    </bean>
    <bean id="petStore" class="com.lele.PetStoreService">
        <!-- collaborators and configuration for this bean go here -->
    </bean>
    <!-- more bean definitions go here -->
</beans>
</code></pre>

*APP.java*

<pre><code>ApplicationContext context = 
  new ClassPathXmlApplicationContext(new String[] {"context.xml"});
PetStoreService service = context.getBean("petStore", PetStoreService.class);

</code></pre>

*Tips*
<pre><code><alias name="fromName" alias="toName"/></code></pre>
<pre><code><bean name="innerClass1" class="com.lele.PetStoreService$Pet"/></code></pre>
<pre><code><bean id="clientService"
    class="examples.ClientService"
    factory-method="createInstance"/>

public class ClientService {
    private static ClientService clientService = new ClientService();
    private ClientService() {}
    public static ClientService createInstance() {
        return clientService;
    }
}
</code></pre>
<pre><code><bean id="serviceLocator" class="examples.DefaultServiceLocator"/>
<bean id="clientService"
    factory-bean="serviceLocator"
    factory-method="createClientServiceInstance"/>
public class DefaultServiceLocator {
    private static ClientService clientService = new ClientServiceImpl();
    private DefaultServiceLocator() {}
    public ClientService createClientServiceInstance() {
        return clientService;
    }
}
</code></pre>
<pre><code><beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">
    <bean id="dependencyInjectionTest" class="com.lele.InjectionTest">
      <constructor-arg ref="bean1"/>
      <constructor-arg value="value1"/>
      <property name="field1" ref="bean2"/>
      <property name="field2" value="value2"/>
    </bean>
</beans>
</code></pre>