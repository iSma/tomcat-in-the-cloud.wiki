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

**28.04**: (9h) We deployed a small cluster with 2 tomcat instances and 1 nginx server as load balancer with docker. Then we implemented a ligth web jsp application that return informations about session data (server ip, session id, request counter) and deploy it on the cluster. It uses the out of the box tomcat session replication solution (DeltaManager) and it worked.

We also tried writing a similar app using Spring Boot, but there seems to be no way of configuring the embedded Tomcat to use DeltaManager (the class isn't included in Spring Boot's dependencies). Only "StandardManager" is available, which offers no replication support.

# Week 7 (3.04 - 9.04)

**04.04**:  (4h) To use DeltaManager, simply add `org.apache.tomcat:tomcat-catalina-ha` as Maven dependency. This doesn't work as-is; more configuration is needed (see [Stackoverflow](https://stackoverflow.com/questions/33623311/how-to-setup-a-spring-boot-application-with-embedded-tomcat-session-clustering)).

**6.04**: (6h) We looked further into the previous problem, hoping to find a more idiomatic (and elegant) way to solve the problem. We also studied Tomcat's clustering source code to understand the mechanisms better. Asked Jean-Frederic Clere for advice by e-mail.

# Week 8 (10.04 - 16.04)

**12.04**: (8h) We finally managed to have a working cluster with Spring Boot with the DeltaManager, by hardcoding the addresses of the nodes of the cluster. But during the process we realized that configuring a Spring Boot application to use a custom session manager is more difficult than expected.
Then we looked on how to create an application with an embedded Tomcat (without Spring Boot), based on a code experiment by Jean-Frederic Clere. We tried this method with our own JSP application, the session replication did not work out of the box but we think that the configuration without Spring Boot will be easier that way.

# Week 9 (17.04 - 23.04)

**21.04**: (8h) We found some solution to have the session replication working with an embedded Tomcat (without Spring Boot) with the DeltaManager, with the node addresses harcoded in the config and also with multicasting. In parallel, we also looked at how deploying our testing apps on Minishift.
For the Spring Boot app we found a solution by using a S2i docker image made for Spring Boot application (https://hub.docker.com/r/codecentric/springboot-maven3-centos/).

**23.04** (3h) Looked into Tomcat's source code to find leads on how to integrate a new solution. Tomcat's architecture seems very complex, we'll have to study it in more detail.
Also, we weren't sure how to inject configuration inside OpenShift containers and found [ConfigMap](https://docs.openshift.org/latest/dev_guide/configmaps.html).

# Week 10 (24.04 - 30.04)

**26.04**: (8h) We tried setting up an OpenShift cluster, with 2 nodes (on 2 different machines). A short guide summarizing the steps we took to get a working installation con be found here: [OpenShift install](https://github.com/iSma/tomcat-in-the-cloud/wiki/OpenShift-install).
The only problem is that applications can't be  deployed (all deployments end in errors). This is something we'll look into another time.

**27.04**: (8h) Looked into some existing solutions based on Infinispan:
- https://github.com/d0k1/infinispan.tomcat
- https://github.com/zvrablik/tomcatInfinispanSessionManager/tree/master/tomcatDistributedSessionManager
Same problem remains: how do Infinispan nodes know about each other? Default configuration uses multicast, but luckily, a solution exists for Kubernetes/OpenShift environments: https://github.com/jgroups-extras/jgroups-kubernetes (uses Kubernetes "Downward API").
To test this out we built a new application, based on the embedded Tomcat example, with following additional features:

- A global counter is stored in a shared cache. This counter is incremented on each request, and is shared among all nodes.
- The value of this counter is returned with the JSON response (under "cache").
- Every 2 seconds all nodes add an entry (identified by their IP address) to the cache.
- A listener is attached to the cache, printing new and modified cache entries to standard output.

Once finished, we tried deploying this application to MiniShift using fabric8, as this would be quicker and easier than building a Docker image by hand. It didn't work out, as Fabric8 refused to cooperate. After unsuccessfully trying out different configuration options and examples found online, we decided to abandon for the day.

**28.04**: (3h) Meeting with Jean-Frederic Clere in Neuchâtel. We discussed our findings concerning as solution based on Infinispan. We finally decide to cut out the middleman and integrate the Kubernetes discovery protocol for JGroups directly into Tomcat (or use JGroups inside Tomcat, whichever is easier and carries fewer dependencies).
While there, we also solved our problem concerning Fabric8 by switching to maven-shade instead of maven-assemble to build the JAR.
But unfortunately, the Infinispan cache wasn't replicated as expected. There's probably more configuration involved.

# Week 11 (01.05 - 07.05)
**01.05**: (5h) Prepare midpoint presentation

# Week 12 (08.05 - 15.05)
**09.05**: (6h) We finally got the infinspan cluster working, we had a log saying that the cluster was enabled ( the issue was the lack of a resource environment variable OPENSHIFT_KUBE_PING_NAMESPACES. But the cache wasn't replicated, so the configuration wasn't totally working. We look a bit deeply into the kube ping implementation, it provides an API that let you discover the other pods of a Kubernetes cluster, we played with it a bit and were able to get all the IP of all the pods of the cluster, but the cache still didn't work.

**12.05**: (6h) To get the configuration finally working we started by trying to enable the lowest level of logs possible, it took us times because all the dependencies weren't using the same logging library. Finally we realised the problem, one port of the pods wasn't correctly exposed. First, we exposed it in the pom.xml file, in the generator configuration of the maven fabric8 plugin but it was wrong. We had to create a "deployment.yml" and add in it the modification we wants. So with the help of this file we exposed the port 8888. Once this port was correctly exposed the Infinispan cache worked.

# Week 14 (22.05-28.05)
**26.05** (8h) We started working on the implementation. First, we analyzed the two options that were available to us: either integrate JGroups into Tomcat and use its KubePing module, or use Tomcat's existing clustering code and implement a membership service that works analogously to KubePing. After some research, we didn't find any existing projects that integrate JGroups with Tomcat, so we decided to go for the second option. We then looked into Kubernetes' *Downward API*, the endpoint of interest is `/api/v1/namespaces/{projectName}/pods`.

**27.05** (6h) The only implementation of MembershipService in Tomcat is McastService (which does multicast peer discovery), so we analyzed this class for clues on how to implement our own. Unfortunately, the code wasn't as straightforward as we'd hoped, so we ended up spending quit some time "reverse-engineering" it, but in the end we had a good grasp on its architecture. We created a skeleton *KubeshipService* class with the minimal required structure.

# Week 15 (29.05-04.06)
**02.06** (8h) Our KubeshipService implementation is now almost working: we extract all important information to construct API calls (host, project name, ...) from environment variables, make the calls and parse the resulting JSON, filter the result and extract the IP addresses of peer pods. We had some problems with the fact that the API calls happen over HTTPS (with a custom certificate), and that authentication is needed for some calls (through a token available in all pods in `/var/run/secrets/kubernetes.io/serviceaccount/token`). Instead of reinventing the wheel, we used code from KubePing to handle authenticated HTTPS requests. What is missing now is simply relaying these IP addresses to Tomcat, as well as improved error handling.

**03.06** (6h) Continue working on testing the KubeshipService implementation. Refactor code at Jean-Frederic's request to allow a text file or other source of member IPs.

# Week 16 (05.06-11.06)
**06.06** (8h) We finished implementing the implementation of the KubeshipService and ran some tests and fixed some issues. We faced a major issue, the cluster master (the pod responsible to deliver session data for new pods ) wasn't correctly set at the creation of new pods. The problem was that the list of pods wasn't correctly ordered so the pod returned as the cluster master was the top of the list sorted alphabetically. We tried various solution but did not find the origin of the wrong sorting. 

# Week 17 (12.06-18.06)
**13.06** (6h) We went to the Red Hat office to met Jean-Frédéric to show him our progress. We also found the solution of our problem, the members were sorted by default using their alive time. As we did not set this value, the ordering was wrong. With the help of the Openshift API we were able to get the creation time of each pods and so compute and set the alive time of each member. Once this alive time was correctly set, we did not face the cluster master issue again.

**16.06** (10h) Working on final report & presentation