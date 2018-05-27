# Neuron
Neuron is a small computing unit that processes the input signal (stimulation) and produces an output signal. The way Neuron processes the input signal determines its so-called Activation Function.

In the context of RCNet:
* The neuron can be simply understood as the envelope of its activation function, where the neuron provides the necessary interface and the activation function performs the calculations
* The interface defined by the neuron is necessary for use in the StateMachine reservoir. By contrast, the FeedForwardNetwork implementation works directly with activation functions and does not require a neuron-defined interface.
