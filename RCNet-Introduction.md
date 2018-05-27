# Implementation principles
* **Independence**. RCNet has and will have all the functionality implemented internally
* **Simplicity**. Inheritance, polymorphism and interfaces are used only where it is really needed. The simplicity of the code is preferred
* **Source code standards**. The [standard naming convention](http://www.dofactory.com/reference/csharp-coding-standards) is used (the only exception is that the fields have an underscore prefix). Source code is fully commented for easy understanding
* **Component design**. Wherever possible, the solution is decomposed into generic, reusable components
* **Xml parameterization**. Each component that is a part of the StateMachine parameterization implements a separate class with initialization parameters having xml constructor and defines the initialization xml element type in RCNetTypes.xsd. The instance of the initialization xml element is always validated by initialization parameters class against the definition before is used. Component must implement public constructor accepting initialization parameters class. 
* **Serializability**. All the components used by StateMachine are serializable
* **Parallel processing**. Where appropriate, parallel processing is implemented to achieve better performance 

# State Machine component view
![State Machine component view](https://github.com/okozelsk/NET/blob/master/RCNet/Docs/Imgs/StateMachineComponents.jpg)

The diagram shows the major interoperable components that together provide StateMachine functionality.
The FeedForwardNetwork and ParallelPerceptron components are completely general implementations, without any relationship to the Reservoir Computing paradigm, and can be used completely independently (for example, for tasks where time-dependent historical data need not be taken into account, it is useful to use FeedForwardNetwork instead of StateMachine).