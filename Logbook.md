# Week 3 (06.03 - 12.03)

**06.03:** First contact by e-mail with Jean-Frederic Clere @ Red Hat. He gave us the task to look into Tomcat's clustering/session management functionality until we all meet next week.

(10h) We tried running 2 Tomcat instances using QEMU/KVM and looked at the [documentation](https://tomcat.apache.org/tomcat-8.0-doc/cluster-howto.html). What we learned:
- By default, Tomcat session replication uses DeltaManager
  - Other instances are hardcoded in configuration file, or discovered using multicast
  - Works under the assumption that the instances are on a secure, trusted network
- Other option is PersistanceManager
  - Stores data in filesystem or JDBC-enable DBMS

Further research showed that solutions external to Tomcat are possible:
- The Spring Framework has its own session management features
  - Can store data in a distributed store (support for Redis, Hazelcast, ...)
- Others:
  - https://github.com/wildfly-clustering/wildfly-clustering-tomcat
  - https://github.com/d0k1/infinispan.tomcat

# Week 4 (13.03 - 19.03)

**13.03**: (5h) Meeting with Jean-Frederic Clere in Neuchâtel. Got more details about the goal of the project and started working on our workplan.

**14.03**: (8h) Prepare slides for initial presentation

**16.03**: (2h) Meeting with Jean-Frederic Clere in Neuchâtel to rehearse our presentation, received tips to improve it.

# Week 5 (20.03 - 26.03)

**20.03**: (4h) Improve our presentation by including the advices from Jean-Frederic Clere.

**21.03**: Initial presentation at the University of Neuchatel.

**23.03**: (5h) Write the initial plan.

# Week 6 (27.03 - 2.04)

**28.04**: We deployed a small cluster with 2 tomcat instances and 1 nginx server as load balancer with docker. Then we implemented a ligth web jsp application that return informations about session data (server ip, session id, request counter) and deploy it on the cluster. It uses the out of the box tomcat session replication solution (DeltaManager) and it worked.

We also tried writing a similar app using Spring Boot, but there seems to be no way of configuring the embedded Tomcat to use DeltaManager (the class isn't included in Spring Boot's dependencies). Only "StandardManager" is available, which offers no replication support.

# Week 7 (3.04 - 9.04)

**04.04**: To use DeltaManager, simply add `org.apache.tomcat:tomcat-catalina-ha` as Maven dependency. This doesn't work as-is; more configuration is needed (see [Stackoverflow](https://stackoverflow.com/questions/33623311/how-to-setup-a-spring-boot-application-with-embedded-tomcat-session-clustering)).

**6.04**: We looked into the sourcecode of the DeltaManager to understand how to programmatically configure the tomcat embedded in Spring Boot.

# Week 8 (10.04 - 16.04)

**12.04**: We finally managed to have a working cluster with Spring Boot with the DeltaManager, to have it working we had to hardcoded the addresses of the nodes of the cluster. But during the process we realised that it will be difficult to modify the session manager of Tomcat to use it with spring boot. Then we looked on how to run a application with a tomcat embedded without Spring Boot and we tried it with our own jsp application, the session replication did not work out of the box but we think that the configuration without spring boot  will be easier with that option.