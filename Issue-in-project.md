Problem 1 /in maven project on jsp creation 
JSP problem – jsp problem javax.servlet.http.httpservlet was not found in java build path
Solution: Project->Properties->Target Runtimes-> select Apache Tomcat

Problem 2 
On running a jsp page in dynamic web project
Solution:
Delete server from window-> show view -> servers
Do configuration again

Problem3
Encoding error on saving file 
Solution 
Change symbol of inverted commas or other symbols.


Problem 4
Unable to add spring library in Maven project
Solution
Copy all jar to project folder .right click ,select build path and click add to build path.

http://stackoverflow.com/questions/20225845/how-to-add-jar-files-for-spring-in-eclipse-ide-project-folder

Problem 5 	
Which xml files to edit in Maven project
Solution both POM and web.xml and then make dispathcher-servlet.xml
http://www.programcreek.com/2014/02/spring-mvc-helloworld-using-maven-in-eclipse/

Problem 6
Error shown in web.xml words are not correctly spelled
Solution
Check console to find error
http://forum.spring.io/forum/spring-projects/web/55066-problem-with-web-xml-in-spring-web-application

Problem 7
org.springframework.web.servlet.DispatcherServlet class not found
Solution
need to add the "Maven Dependency" in the Deployement Assembly
•	right click on your project and choose properties.
•	click on Deployement Assembly.
•	click add
•	click on "Java Build Path Entries"
•	select Maven Dependencies"
•	click Finish.
That it!! rebuild and deploy again

http://stackoverflow.com/questions/11227395/java-lang-classnotfoundexception-org-springframework-web-servlet-dispatcherserv

Problem8

Website got distorted after I changed web.xml
Solution
Web.xml set url pattern of application 

Problem 9
Maven project showing cross error
Means error in filtering resource
Solution
Right click project > maven> update project
http://stackoverflow.com/questions/18145774/eclipse-an-error-occurred-while-filtering-resources

Problem 10
Bootstrap not showing drop down menu
Add line of jquery.js
Before bootstrap.min.js


