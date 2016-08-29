	面向连接编程是一个完整的工具体系,从web的mvc到持久层，从开发工具到分布式部署，从本地工具到远程服务容器，一套完整的开发和部署体系，从而可以使用户摆脱那种拼拼补补的开发现状和运维状况。
	
面向连接的工具体系的优势在于，在架构层面，比spring更简单易用，比osgi更省事，比nodejs在服务器端的开发更规范，而且与java共生。它支持搭建像神经网络这样的大型分布式运维环境

	其中的ecm开发工具包兼有spring、osgi、nodejs的功能。支持面向模块开发与部署，热插拔。 	
	其中的net开发工具包,支持web的开发，并且可以完全使用js开发web应用，它的语法更接近于流行的nodejs，其它功能包含有基于netty的nio也包含有自行开发的nio框架rio,rio叫响应式nio框架，它即有nio的优势，又有同步等待响应的能力。
	其中的plus开发工具包，进一步增强了连接的能力，如web应用的插件化（支持像eclipse这样的插件架构），支持像webservice这种远程服务的能力，支持云计算芯片的开发。
	其中的netdisk是基于mongodb的增强开发工具包，它实现了网盘的各种功能，支持文件随机存取及结构化数据存取，支持多维，用户配额，开发上类似sql语法支持、对象映射支持。
	其中的神经元命令行工具，具有像tomcat/jetty等服务容器的功能，更多的是它具有向后连接的特性，是组建大型分布式神经网络的节点工具。它的目的就是组建神经网络集群。
	其中的mdisk命令行工具，它是以命令行窗口实现的网盘工具，以netdisk为核心，方便mongodb的开发、测试和运维管理。它用起来非常简单，只要连到你的mongodb即可将mongodb当成网盘数据库，且对原mongodb的库不受影响。
	其中的cjnet 用于调试neuron中的应用程序和netsite中的应用程序，它是一个cj studio产品系中有关net产品开发和调试必不可少的工具。
	其中的netsite也是一个像tomcat/jetty等服务容器的命令行工具，它与神经元的区别在于，它只能部署在神经网络的终端，而不能成为其中间节点。它的优点在于，它可以部署成百上千个应用，而在一个神经元节点上一般不这么做。此工具暂时停止了升级。

Oriented programming connection is a complete tool system, from the web MVC to the persistence layer, from a development tool to distributed deployment, from the local to the remote service container, a set of complete development and deployment of the system, which can enables users to get rid of that spell Bubu development present situation and operation situation.
Oriented tool system connected to the advantage, at the architecture level, than the spring more simple and easy to use, more convenient than the OSGi, than nodejs server development more standardized, and Java and symbiosis. It supports a large distributed environment such as neural networks.
One of the ECM development kit has the function of spring, OSGi, nodejs. Support for module development and deployment, hot plug.
The net development kit, support for web development and can fully use js to develop web applications, its syntax is closer to popular nodejs, other function contains a netty NiO based on also contains a self-developed NiO framework Rio, Rio is called to respond to NiO framework, it is NiO advantages and synchronization waiting response ability.
The plus development kit, and further enhance the capacity of the connection, such as web application plug-ins (like eclipse plug-in framework such), support like WebService this remote service support cloud computing chip development.
Mongodb enhanced development kit, which implements the various functions of the network disk based on support random access file and structured data access, support multidimensional the netdisk user quotas and develop similar SQL syntax support, object mapping support.
One of the neurons in the command line tool, with the function such as tomcat/jetty and other service containers, more is it has the characteristics of backward connection, is the formation of large-scale distributed neural network node tools. Its purpose is to set up a neural network cluster.
Is the mdisk command-line tool to command line window to achieve the network disk tool, to netdisk as the core, convenient mongodb development, testing, operation, maintenance and management. It is very simple to use, as long as connected to your mongodb can be the mongodb as network disk database, and the original mongodb database is not affected.
One of the cjnet for debugging neuron applications and netsite applications, it is a studio CJ product line of the net product development and debugging essential tools.
One of the netsite is a command line tool, such as tomcat/jetty and other services, it is the difference between neurons, it can only be deployed in the terminal of the neural network, and can not become its middle node. Its advantage is that it can be deployed hundreds of applications, and in a neuron node does not generally do so. This tool temporarily stopped the upgrade.