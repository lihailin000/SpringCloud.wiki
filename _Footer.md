# Spring Cloud
Spring Cloud为开发人员提供了工具，以快速构建分布式系统中的一些常见模式（例如，配置管理，服务发现，断路器，智能路由，微代理，控制总线，一次性令牌，全局锁，领导选举，分布式会话，群集状态）。
    分布式系统的协调导致了样板式样，并且使用Spring Cloud开发人员可以快速支持实现这些样板的服务和应用程序。它们可以在任何分布式环境中很好地工作，包括开发人员自己的笔记本电脑，裸机数据中心以及Cloud Foundry等托管平台。
特征
    Spring Cloud专注于为典型的用例和可扩展性机制（包括其他用例）提供良好的现成体验。分布式/版本化配置、服务注册和发现、路由、服务到服务的呼叫、负载均衡、断路器、全局锁、领导选举和集群状态、分布式消息传递
    SpringCloud：标准/规范，抽象、逻辑层面，不回具体实现，一般提供接口或抽象类。
实现：SpringCloud自己的实现，各个厂商的实现，Alibaba、Netflix
Spring Framework：IoC、DI、Event、MVC、AOP、JDBC
SpringCloud和Docker、k8s、Service Mesh等关系
SpringCLoud解决服务间的接口调用：
服务注册中心：服务的注册与发现：eureka、nacos（ali）、consul、zookeeper
