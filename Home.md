# Reservoir Computing for .NET (RCNet)
RCNet is a .net machine learning library providing the [reservoir computing](https://en.wikipedia.org/wiki/Reservoir_computing) methods freely available for .net developers.
<br>
Two main reservoir computing methods are called Echo State Network (ESN) and Liquid State Machine (LSM).
RCNet supports both of these methods. However, since ESN and LSM are based on very similar principles, RCNet brings the option to combine them at the same time which could open up new interesting possibilities. This general implementation is called "**State Machine**" in the context of RCNet.

RCNet honors the following implementation rules:
* **Independence**. RCNet should have all the functionality implemented internally
* **Simplicity**. Inheritance, polymorphism and interfaces are used only where it is really needed. The simplicity of the code is preferred
* **Source code standards**. The [standard naming convention](http://www.dofactory.com/reference/csharp-coding-standards) is used (the only exception is that the fields have an underscore prefix). Source code should be fully commented for easy understanding
* **Component design**. Wherever it is reasonable, the solution should be decomposed into generic and reusable components
* **Xml parameterization**. Every component that is a part of the _StateMachine_ has its own related settings class providing validated initialization parameters. Every settings class has to have defined initialization xml element type in RCNetTypes.xsd and implemented constructor accepting initialization xml element of that type. Every settings class also has to implement non-xml constructor and to provide initialization xml element through GetXml method
* **Serializability**. All components that are required for _StateMachine_ operation must be serializable
* **Parallel processing**. Where appropriate, parallel processing should be implemented to achieve better performance 

<br/>
<br/>
<br/>

