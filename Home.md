# Reservoir Computing for .NET (RCNet)
The aim of the project is to make the [reservoir computing](https://en.wikipedia.org/wiki/Reservoir_computing) methods  easy to use and available for .net platform without dependency on external heterogeneous libraries.
Two main reservoir computing methods are called Echo State Network (ESN) and Liquid State Machine (LSM).
The implemented solution supports both of these methods. However, since ESN and LSM are based on very similar principles, RCNet brings the option to combine them at the same time. This approach, as I believe, opens up new interesting possibilities. This general implementation is called "**State Machine**" in the context of RCNet.

## Reservoir Computing conceptual view
I have no ambition to describe here the principles of the reservoir computing paradigm theoretically, there are many available documents on the Internet that explain the issue in detail. Primary aim of these pages is to describe the use of the RCNet library and I want to keep things as simple as possible. Still, I will allow a very brief introduction to the reservoir computing concept to facilitate understanding of RCNet library purpose.

Recurrent neural networks (RNNs) are very well suited for processing time-dependent data such as
* Forecasting the development of time series
* Classification (pattern recognition, etc.)

Reservoir computing makes it possible to use the benefits of the recurrent network very efficiently. Efficiency lies in the fact that the synapses and their weights in the recurrent network (called reservoir) are randomly chosen at the beginning and remain fixed (in contrast with traditional training methods for RNNs). Only the Readout layer is trained, most often very simply, by the linear regression.


![Reservoir Computing conceptual view](https://github.com/okozelsk/NET/blob/master/RCNet/Docs/Imgs/ReservoirComputing.jpg)

**Figure explanation:**
* The data flow direction is from left to right
* The input data is inserted into the reservoir via special input neurons (yellow balls). The task of input neuron is to prepare incoming data (always considered as analog) into the desired form: analog or spike train. "Analog form" means just the same value as the incoming value (no magic). "Spike train form" means input value converted into the series of time-varying pulses (spikes) representing input value. Spike train will be explained later
* Recurrently connected hidden neurons (blue balls) do the nonlinear transformation and provides reservoir dynamics. Input signal of each hidden neuron consists of summed weighted output signals from connected hidden neurons and input neurons. This can be a little confusing. Everyone probably thinks of the order in which the hidden neurons count their signals? The answer is simple. It does not matter. The signal that provides the neuron to the other neurons corresponds to the state at the last completed recomputation of the entire reservoir (T - 1).
* At each time point, the historical and current input data are described by the current state of the reservoir neurons. The states of reservoir neurons are so-called predictors (In fact, the relationship of the current state of the neuron to the predictor is a little more complicated and will be explained later)
* Predictors are sent to be processed by the readout layer

**Hints:**
* The reservoir is simply the data preprocessor
* The reservoir typically contains hundreds (and sometimes thousands) of recurrently connected neurons
* The influence of historical data on the current states of hidden neurons is weakening in time. Memory capacity of the reservoir depends on the number of hidden neurons, their interconnection density, their type and the processing parameters of the neurons
* The weights of the synapses play an important role. It is necessary to ensure that the input signal will pass through the reservoir and pass through it without the neurons being oversaturated.
* The rich reservoir dynamics allows to train readout layer to map the same predictors to the different outputs (predictions) at the same time
* Different uses require different reservoir handling. There is a big difference between the continuous predictions of time series and classifications. For the time series, it is necessary to ensure that the states of the neurons are not affected by the initial state of the reservoir. This is solved by the fact that the first N reservoir states are not sent as the predictors to the readout layer (aka Reservoir boot phase). It is also necessary to keep the current neuron states for the next prediction when new input data (T + 1 time) is available.
In the case of a classifier, it is different. Here is an input pattern (sequence) that represents time-dependent data and a decision is expected. In this case, it is the mistake to keep states of the reservoir neurons from the previous pattern/decisions. The reservoir starts for each pattern from the beginning. The entire pattern is processed by the reservoir and only the final state of the neurons is sent as the predictors to be processed on readout layer

**Simplified training scenario:**
1. Collect all known input and desired output data
1. Normalize and standardize the data
1. Transform the collection of input data into a collection of predictors
1. Train readout layer to be able to map the predictors to the desired outputs

**The use of a trained network:**
1. Get next known input data
1. Normalize and standardize the data by the same way as during the training
1. Transform the input data through a reservoir into the predictors
1. Push predictors into the readout layer and let it to compute outputs (predictions)

### Readout layer
The readout layer task is to map predictors from the reservoir to the values of one or more network output fields.
The so-called supervised training is used and each output field is trained separately. The most commonly used technique is [linear regression](https://en.wikipedia.org/wiki/Linear_regression) where weights (linear coefficients) are searched that best directly map the predictors to the corresponding desired output field values.



**_[\-\-\> Next page](https://github.com/okozelsk/NET/wiki/1.-Implementation-principles)_**
