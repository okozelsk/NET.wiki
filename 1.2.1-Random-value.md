Random value generation is governed by a common algorithm, internally implemented as an extension of the standard _Random_ class. In RCNet, random values are used very often and it is usually necessary to specify parameters for the random value generation algorithm in some part of the initialization xml. <br/>
The common algorithm has parameters that match the "RandomValueType" type in RCNetTypes.xds defined as follows:
```xml
  <!-- Random value element -->
  <xs:complexType name="RandomValueType">
    <xs:attribute type="xs:double" name="min" use="required"/>
    <xs:attribute type="xs:double" name="max" use="required"/>
    <xs:attribute type="xs:boolean" name="randomSign" use="optional" default="false"/>
    <xs:attribute type="RandomDistributionType" name="distribution" use="optional" default="Uniform"/>
  </xs:complexType>
```
Example of the xml element:
```xml
  <exampleRandomValue min="-1" max="1" randomSign="false" distribution="Uniform"/>
```

### Element of the type "RandomValueType"
|Attribute|Description|
|--|--|
|min,max|The base range of the random value is defined by the "min" and "max" borders. Parameters are real numbers, so they can be negative. The condition that "min" is less than or equal to "max" must be met|
|randomSign|Parameter may be true or false and determines whether the sign of the selected value will be additionally randomly changed|
|distribution|In RCNet are implemented "Uniform" and "Gaussian" distributions. For more information see the [Uniform](https://en.wikipedia.org/wiki/Uniform_distribution_(continuous)) and [Normal](https://en.wikipedia.org/wiki/Normal_distribution) distributions on wiki pages|


### Algorithm pseudocode
1. Generate random value within the range "min" and "max", using specified "distribution"
2. If the "randomSign" is set to true
   * randomly generate a sign (-1 or 1)
   * multiply random value by the generated sign

### Hints
* If you want to generate random values from continuous range, specify appropriate "min" and "max" and set "randomSign" to "false". For example specify "min"=-2.5, "max"=3.1 to generate random values within the range \<-2.5, 3.1\>
* If you want to generate random values within the positive and negative range, specify positive "min" and "max" and set "randomSign" to "true".  For example specify "min"=1, "max"=2 to generate random values within the ranges \<-2, -1\> and  \<1, 2\>


**_[\-\-\> Next page](https://github.com/okozelsk/NET/wiki/2.2.-Neuron-and-Activation-Function)_**
