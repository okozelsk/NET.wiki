# Reservoir Computing for .NET (RCNet)
The aim of the project is to make the [reservoir computing](https://en.wikipedia.org/wiki/Reservoir_computing) methods  easy to use and available for .net platform without dependency on external heterogeneous libraries.
Two main reservoir computing methods are called Echo State Network (ESN) and Liquid State Machine (LSM).
The implemented solution supports both of these methods. However, since ESN and LSM are based on very similar principles, RCNet brings the option to combine them at the same time. This approach, as I believe, opens up new interesting possibilities. This general implementation is called "**State Machine**" in the context of RCNet.

## State Machine conceptual view
I have no ambition to describe here the principles of the reservoir computing paradigm theoretically, there are many available documents on the Internet that explain the issue in detail. Primary aim of these pages is to describe the use of the RCNet library. Still, I will allow a very brief introduction to the reservoir computing concept to facilitate understanding of RCNet library purpose.

Reservoir computing makes it possible to use the recurrent network very efficiently to process time dependent data such as
* Forecasting the development of time series
* Classification (pattern recognition, etc.)

Efficiency lies in the fact that the synapses and their weights in the recurrent network (called reservoir) are randomly chosen at the beginning and remain fixed (in contrast with traditional training methods for RNNs). Only the Readout layer is trained, most often very simply, by the linear regression.


![State Machine conceptual view](https://github.com/okozelsk/NET/blob/master/RCNet/Docs/Imgs/StateMachine.jpg)

**Figure explanation:**
* The data flow direction is from left to right
* The input data is inserted into the reservoir via special input neurons (yellow balls). The task of input neuron is to prepare incoming data (always considered as analog) into the desired form: analog or spike train. "Analog form" means just the same value as the incoming value (no magic). "Spike train form" means input value converted into the series of time-varying pulses (spikes) representing input value. Spike train will be explained later
* Recurrently connected hidden neurons (blue balls) do the nonlinear transformation and provides reservoir dynamics. Input signal of each hidden neuron consists of summed weighted output signals (states) from connected hidden neurons and input neurons. This can be a little confusing. Everyone probably thinks of the order in which the hidden neurons count their new state? The answer is simple. It does not matter. Each neuron provides its finished state, i.e., the state before the current reservoir recomputation. This allows to use parallel processing.
* At each time point, the historical and current input data are described by the current state of the reservoir neurons. The states of reservoir neurons are so-called predictors
* Predictors are sent to be processed by the readout layer

**Hints:**
* The reservoir is simply the data preprocessor
* The reservoir typically contains hundreds (and sometimes thousands) of recurrently connected neurons
* The influence of historical data on the current states of hidden neurons is weakening in time. Memory capacity of the reservoir depends on the number of hidden neurons, their interconnection density, their type and the processing parameters of the neurons
* The rich reservoir dynamics allows to readout different output predictions (values) from the same predictors at the same time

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

## For those who want to dive deeper to theory
* [http://www.scholarpedia.org/article/Echo_state_network](http://www.scholarpedia.org/article/Echo_state_network)
* [http://neuronaldynamics.epfl.ch/online/index.html](http://neuronaldynamics.epfl.ch/online/index.html)



