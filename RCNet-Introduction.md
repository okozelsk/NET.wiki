# Implementation principles
* **Independence**. RCNet has and will have all the functionality implemented internally
* **Simplicity**. Inheritance, polymorphism and interfaces are used only where it is really needed. The simplicity of the code is preferred
* **Source code standards**. The [standard naming convention](http://www.dofactory.com/reference/csharp-coding-standards) is used (the only exception is that the fields have an underscore prefix). Source code is fully commented for easy understanding
* **Component design**. Wherever possible, the solution is decomposed into generic, reusable components
* **Xml parameters**. Each component that is part of the StateMachine parameterization implements a separate class with initialization parameters, the xml constructor, and defines the initialization xml element in RCNetTypes.xsd. The instance of the initialization xml element is validated against the definition in RCNetTypes.xsd before use

