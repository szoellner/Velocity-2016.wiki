Platform Haiku: "Here is my source code, Run it in the cloud for me, I do not care how"

Find Casey at caseywest.com, @caseywest

6 characteristics of operationally mature prod env:
* Dynamic DNS, routing, load balancing - can't wait for hours/days for requests to be fulfilled
* Manage dependence between apps and services - backing services broker
* Infra automation and orchestration - automatic allocation and decommissioning of resources as needed
* Health management, monitoring, and recovery - failures happen, env should know of the failure and recover (with a notification), includes app resilience
* Immutable artifact respository - Docker registry/repo, something inside production. So once something is in prod, you can quickly build and quickly scale up
* Log aggregation - need to get logs about how app behaving in prod

Like a car, a platform is a compilation of a number of components

Structured Platform - Cloud Foundry - cloudfoundry.org<br>
Container Scheduler - Kubernetes - kubernetes.io.  Just a scheduler, need to create Docker container first

Container scheduling gives 5 of 6 of the above, just not Log aggregation

Platform (Cloud Foundry example) will build container and run container, and has a container scheduler as part of platform
