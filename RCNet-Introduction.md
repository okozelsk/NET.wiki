# Implementation principles
* **Independence**. RCNet has and will have all the functionality implemented internally
* **Simplicity**. Inheritance, polymorphism and interfaces are used only where it is really needed. The simplicity of the code is preferred
* **Source code standards**. The [standard naming convention](http://www.dofactory.com/reference/csharp-coding-standards) is used (the only exception is that the fields have an underscore prefix). Source code is fully commented for easy understanding
* **Component design**. Wherever possible, the solution is decomposed into generic, reusable components
* **Xml constructors**. The components that are part of the StateMachine parameterization implements the xml constructor, defines the appropriate xsd and validates the input xml element when initializing

