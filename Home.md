# Reservoir Computing for .NET (RCNet)
The aim of the project is to make the [reservoir computing](https://en.wikipedia.org/wiki/Reservoir_computing) methods  easy to use and available for .net platform without dependency on external heterogeneous libraries.
Two main reservoir computing methods are called Echo State Network (ESN) and Liquid State Machine (LSM).
The implemented solution supports both of these methods. However, since both ESN and LSM are based on very similar principles, it is also possible to combine them. It is possible to connect analog and spiking neurons within one reservoir. It is also possible to define separate analog and spiking reservoirs and then use them at the same time. This approach, as I believe, opens up new interesting possibilities.
This general implementation is called "State Machine" in the context of RCNet.

## State Machine conceptual view
The aim of these pages is not to describe the principles of functioning theoretically, there are many available documents on the Internet that explain the issue in detail. The aim of these pages is to describe the use of the RCNet library. Still, I will allow a very brief conceptual introduction to the problem of the reservoir computing paradigm.

![State Machine conceptual view](https://github.com/okozelsk/NET/blob/master/RCNet/Docs/Imgs/StateMachine.jpg)

**Figure explanation:**
* The data flow direction is from left to right
* The input data is inserted into the reservoir via special input neurons (yellow balls). The task of input neurons is to prepare input data into the desired form (analog data or spike train)
* 
* 
* 
* 

**Training steps:**
1. Collect all known input and desired output data pairs
1. Normalize and standardize the data
1. Transform the input data through a reservoir with recurrently connected neurons into a set of predictors
1. Train readout layer to be able to map the predictors to the desired outputs as best as possible

**Usage steps:**
1. Get next known input data
1. Normalize and standardize the data by the same way as during the training
1. Transform the input data into predictors
1. Let readout layer to compute output data (prediction)

