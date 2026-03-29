# Spring 框架

> xiaorui，自己结合经历进行面试常见知识点的简要归纳与总结。

## Spring、Spring MVC、Spring Boot

- Spring 包含了多个功能模块，其中最重要的是 Spring-Core（主要提供 IoC 依赖注入功能的支持） 模块， Spring 中的其他模块（比如 Spring MVC）的功能实现基本都需要依赖于该模块。
- Spring MVC 是 Spring 中的一个很重要的模块，主要赋予 Spring 快速构建 MVC 架构的 Web 程序的能力。MVC 是模型(Model)、视图(View)、控制器(Controller)的简写，其核心思想是通过将业务逻辑、数据、显示分离来组织代码。
- Spring Boot 只是简化了配置，如果需要构建 MVC 架构的 Web 程序，还是需要使用 Spring MVC 作为 MVC 框架，只是说 Spring Boot 简化了 Spring MVC 的很多配置，真正做到开箱即用！

> Spring 旨在简化 J2EE 企业应用程序开发。Spring Boot 旨在简化 Spring 开发（减少配置文件，开箱即用！）。

## Ioc

IoC （Inversion of Control ）即控制反转/反转控制。它是一种思想不是一个技术实现。描述的是：Java 开发领域对象的创建以及管理的问题。

- 控制 ：指的是对象创建（实例化、管理）的权力
- 反转 ：控制权交给外部环境（IoC 容器）

> 例如，现有类 A 依赖于类 B
> - 传统的开发方式 ： 往往是在类 A 中手动通过 new 关键字来 new 一个 B 的对象出来
> - 使用 IoC 思想的开发方式 ：不通过 new 关键字来创建对象，而是通过 IoC 容器(Spring 框架) 来帮助我们实例化对象。我们需要哪个对象，直接从 IoC 容器里面去取即可

好处：
- 对象之间的耦合度或者说依赖程度降低
- 资源变的容易管理；比如用 Spring 容器提供的话很容易就可以实现一个单例

> IOC 容器的两种实现
> 1. BeanFactory：懒加载，getBean 时才创建；基础 IOC 能力；启动速度快；资源受限环境
> 2. ApplicationContext：预加载，启动时创建所有单例；增加事件发布、国际化、AOP 代理；启动速度慢一些，但能提前暴露配置问题；生产环境标配

### Bean

简单来说，Bean 代指的就是那些被 IoC 容器所管理的对象。

#### 将一个类声明为 Bean 的注解有哪些

- @Component：通用的注解，可标注任意类为 Spring 组件。如果一个 Bean 不知道属于哪个层，可以使用 @Component 注解标注
- @Repository : 对应持久层即 Dao 层，主要用于数据库相关操作
- @Service : 对应服务层，主要涉及一些复杂的逻辑，需要用到 Dao 层
- @Controller : 对应 Spring MVC 控制层，主要用于接受用户请求并调用 Service 层返回数据给前端页面

#### 注入 Bean 的注解有哪些

- @Autowired：是 Spring 内置的注解，默认注入逻辑为先按类型（byType）匹配，若存在多个同类型 Bean，则再尝试按名称（byName）筛选
- @Resource：Spring 对 @Resource（无参数情况）的处理逻辑，先按名称（byName）匹配，找不到同名的 Bean，再回退到按类型（byType）匹配
- @Inject

> 考虑到 @Resource 的语义更清晰（名称优先），并且是 Java 标准，能减少对 Spring 框架的强耦合，我们通常更推荐使用 @Resource，尤其是在需要按名称注入的场景下。
> 而 @Autowired 配合构造器注入，在实现依赖注入的不可变性和强制性方面有优势，也是一种非常好的实践。

#### 注入 Bean 的方式有哪些

依赖注入 (Dependency Injection, DI) 的常见方式：
- 构造函数注入：通过类的构造函数来注入依赖项
- Setter 注入：通过类的 Setter 方法来注入依赖项
- Field（字段） 注入：直接在类的字段上使用注解（如 @Autowired 或 @Resource）来注入依赖项

> Spring 官方推荐构造函数注入，这种注入方式的优势如下：
> - 依赖完整性：确保所有必需依赖在对象创建时就被注入，避免了空指针异常的风险。
> - 不可变性：有助于创建不可变对象，提高了线程安全性。初始化保证：组件在使用前已完全初始化，减少了潜在的错误。
> - 测试便利性：在单元测试中，可以直接通过构造函数传入模拟的依赖项，而不必依赖 Spring 容器进行注入。

#### Bean 的生命周期

Spring Bean 的生命周期核心就是 从创建到销毁的整个过程，Spring 在这个过程中预留了大量扩展点，让我们能在各个阶段插入自定义逻辑。
    
1. 创建实例：当 Spring 容器启动时，根据配置文件或注解，Spring 会首先实例化 Bean
2. 属性注入：在实例化之后，Spring 容器会通过构造器、setter 方法或注解将其他 Bean 的依赖注入进来
3. 初始化：如果 Bean 实现了 InitializingBean 接口或者使用了 @PostConstruct 注解，Spring 会在依赖注入完成后调用相应的初始化方
4. 使用：Bean 被放入容器供其他组件使用
5. 销毁：如果 Bean 实现了 DisposableBean 接口或使用了 @PreDestroy 注解，Spring 会在容器关闭时调用销毁方法

#### 循环依赖

循环依赖（Circular Dependency）是指 两个或多个模块、类、组件之间相互依赖，形成一个闭环。（Bean 对象循环引用，是两个或多个 Bean 之间相互持有对方的引用）

关键就是 提前暴露未完全创建完毕的 Bean。
在 Spring 中主要是使用 三级缓存 来解决了循环依赖：
- 一级缓存（Singleton Objects Map）: 用于存储完全初始化完成的单例 Bean。 
- 二级缓存（Early Singleton Objects Map）: 用于存储尚未完全初始化，但已实例化的 Bean，用于提前暴露对象，避免循环依赖问题。 
- 三级缓存（Singleton Factories Map）: 用于存储对象工厂，当需要时，可以通过工厂创建早期 Bean（特别是为了支持 AOP 代理对象的创建）。
- 
解决步骤：
- Spring 首先创建 Bean 实例，并将其加入三级缓存中（Factory）。 
- 当一个 Bean 依赖另一个未初始化的 Bean 时，Spring 会从三级缓存中获取 Bean 的工厂，并生成该 Bean 的代理对象。 
- 代理对象存入二级缓存，解决循环依赖。 
- 一旦所有依赖 Bean 被 完全初始化，Bean 将转移到一级缓存中。

> Spring 之所以需要 三级缓存 而不是简单的二级缓存，主要原因在于 AOP 代理 和 Bean 的早期引用问题。 
> 二级缓存虽然可以解决循环依赖的问题，但在涉及到 动态代理（AOP） 时，直接使用二级缓存不做任何处理会导致我们 拿到的 Bean 是未代理的原始对象。
> 如果二级缓存内存放的都是代理对象，则违反了 Bean 的生命周期。 如果仅仅只是为了破解循环依赖，二级缓存够了，压根就不必要三级。


## AOP

AOP(Aspect-Oriented Programming:面向切面编程)能够将那些与业务无关，却为业务模块所共同调用的逻辑或责任（例如事务处理、日志管理、权限控制等）封装起来，便于减少系统的重复代码，降低模块间的耦合度，并有利于未来的可拓展性和可维护性。

AOP 切面编程涉及到的一些专业术语：
1. 目标(Target)：被通知的对象
2. 代理(Proxy)：向目标对象应用通知之后创建的代理对象
3. 连接点(JoinPoint)：目标对象的所属类中，定义的所有方法均为连接点
4. 切入点(Pointcut)：被切面拦截/增强的连接点（切入点一定是连接点，连接点不一定是切入点）
5. 通知(Advice)：增强的逻辑/代码，也即拦截到目标对象的连接点之后要做的事情
6. 切面(Aspect)：切入点(Pointcut)+通知(Advice)
7. 织入(Weaving)：将通知应用到目标对象，进而生成代理对象的过程动作

### Spring AOP 和 AspectJ

Spring AOP
1. 运行时增强（基于动态代理）；支持方法级（Spring Bean 范围内，不支持 final 和 staic 方法）切入点；运行时依赖代理，有一定开销，切面多时性能较低；适用于 Spring 应用下比较简单的 AOP 需求
2. AspectJ：编译时增强、类加载时增强（直接操作字节码）；支持方法级、字段、构造器、静态方法等切入点；运行时无代理开销，性能更高；适用于高性能、高复杂度的 AOP 需求

> Spring AOP 是基于动态代理的，如果要代理的对象，实现了某个接口，那么 Spring AOP 会使用 JDK Proxy，去创建代理对象，
> 而对于没有实现接口的对象，就无法使用 JDK Proxy 去进行代理了，这时候 Spring AOP 会使用 Cglib 生成一个被代理对象的子类来作为代理.

## Spring MVC

MVC 是模型(Model)、视图(View)、控制器(Controller)的简写，其核心思想是通过将业务逻辑、数据、显示分离来组织代码。

工作流程可以分为以下几个关键步骤：
1. 客户端请求：浏览器向服务器发送 HTTP 请求
2. DispatcherServlet：所有的请求首先由 Spring MVC 的核心 前端控制器 DispatcherServlet 接收，它充当整个流程的调度中心
3. 处理器映射（Handler Mapping）：DispatcherServlet 根据请求的 URL 使用处理器映射器找到对应的控制器（Controller）
4. 控制器（Controller）：控制器接收请求并处理业务逻辑，通常通过注解 @Controller 和 @RequestMapping 定义请求的映射方法
5. 模型和视图（ModelAndView）：控制器处理完业务逻辑后，将数据封装到模型对象中，并指定返回的视图名称
6. 视图解析器（ViewResolver）：DispatcherServlet 调用视图解析器，将逻辑视图名称解析为实际的视图，如 JSP、Thymeleaf 等模板引擎
7. 视图渲染：视图渲染引擎根据模型中的数据生成 HTML 页面并返回给客户端

> 上述流程是传统开发模式（JSP，Thymeleaf 等）的工作原理。然而现在主流的开发方式是前后端分离，这种情况下 Spring MVC 的 View 概念发生了一些变化。 由于 View 通常由前端框架（Vue, React 等）来处理，后端不再负责渲染页面，而是只负责提供数据，因此：
> - 前后端分离时，后端通常不再返回具体的视图，而是返回纯数据（通常是 JSON 格式），由前端负责渲染和展示。
> - View 的部分在前后端分离的场景下往往不需要设置，Spring MVC 的控制器方法只需要返回数据，不再返回 ModelAndView，而是直接返回数据，Spring 会自动将其转换为 JSON 格式。相应的，ViewResolver 也将不再被使用。
> 怎么做到呢
> - 使用 @RestController 注解代替传统的 @Controller 注解，这样所有方法默认会返回 JSON 格式的数据，而不是试图解析视图。
> - 如果使用的是 @Controller，可以结合 @ResponseBody 注解来返回 JSON。


