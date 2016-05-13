Problem 1
<mvc:annotation-driven /> is not bound
Solution 
in dispatcher file include 
Declaration in xmlns:mvc
And in xsi: include mvc and mvc.xsd


Adding these two line in declaration xmlns:mvc="http://www.springframework.org/schema/mvc"
xsi:schemaLocation="http://www.springframework.org/schema/mvc
location where to add is shown below

<beans xmlns="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:mvc="http://www.springframework.org/schema/mvc"
xmlns:tx="http://www.springframework.org/schema/tx"
xmlns:context="http://www.springframework.org/schema/context"
xsi:schemaLocation="http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc-3.1.xsd
                    http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-3.1.xsd     
                    http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.1.xsd
                    http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.1.xsd">


For calling different controllers for different URLs
<bean class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping"/>

		<bean name="/userRegistration.htm" class="com.vaannila.web.UserController" />
	<bean name="/userSuccess.htm" class="com.vaannila.web.UserSuccessController" />
	
Error 2 
Not able to refer image
Or for error
Handler processing failed; nested exception is java.lang.NoClassDefFoundError: javax/servlet/jsp/jstl/core/Config
In web page include tag library
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
 And write image code like this
<img src="<c:url value="/resources/img/image.jpg" />" />

Solution Add dependency in pom.xml


http://stackoverflow.com/questions/1483063/how-to-handle-static-content-in-spring-mvc


Error  3
org.springframework.web.servlet.DispatcherServlet noHandlerFound 
WARNING: No mapping found for HTTP request with URI [/gitsystem/] in DispatcherServlet with name 'dispatcher'
Solution	
Add these lines in dispatcher-servlet.xml
Add <context:component-scan base-package="com.ibm.app.*" />
This package is of controller