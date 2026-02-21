## Why use namespaces
- For complex apps that have multiple deployments, resources like configMaps, secrets. Default namespace will be filled with components. It'll be difficult to have overview about what's in there.
- Better way is to group resources into namespaces, for example database namespace where we group database components and all we need to deploy it. Elastic stack namespace, nginx namespace etc..
- K8s recommend that we shouldn't use namespaces if we have small projects.
- Having many teams, better to use namespaces too, if two have accidentally deployments with same name, they would override first team deployment. This is a good usecase for namespaces.
- Staging and production development in same cluster, to avoid deployign same components in both environment twice, we use namespaces
- We can define resources per namespace, to limit some teams for overusing cpu, memory available in the kubernetes cluster.
- Each namespace defines its own ConfigMap, Secret. 
Service can be shared among namespaces.