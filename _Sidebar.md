ECM connection oriented electronic model development kit

Is the basis of the connection oriented programming tool kit, it has the function of spring, OSGi, nodejs. Support for module development and deployment, hot plug.
Text:
First, as a service container, the definition of service support:
1 support the annotation method
2 support XML mode
3 support JSON mode
4 supports the above definition of mixed mode
5 support reverse injection
6 support attribute values, method parameter values, even into the code can also be injected into the code
7 support any kind of method injection (spring only support factory method, boring)
8 support aspect oriented programming, aspect interception, powerful, simple structure, and even support the use of JSS services to intercept Java method. Simple to use
9 support by type search service
10 support to search for services according to the category of external categories
11 support adapter objects. Adapter objects can be converted to any type, so as to achieve the weak type of service.
Two, as a OSGi container, it is set (logically called chip) as a fulcrum, support:
1 assembly of the loading, start, stop, uninstall.
Type dependency and extension between assemblies 2
The strong dependency of the service instance between the 3 assembly
4 support external services, external types, external components can be acquired outside the assembly
Three, as a nodejs container, it has a similar nodejs syntax structure, studio CJ products are referred to as JSS services, it has:
1.exports derived external function (imitation nodejs)
2.imports import assembly and module environment (to get the service container)
3.head object, each JSS service is declared with the header object
4 support JSS service and Java service mix
5 supports multi threading JSS services
6 to support the development of Web JSS program