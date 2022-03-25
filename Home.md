Welcome to the Persistent-activity wiki!

This model is inspired by Compte et al.,2000 and an exercise of neural dynamics textbook. 

To use this model you will need the Brian2 package for neural simulations (https://brian2.readthedocs.io/en/stable/).

This is a leaky integrate and fire model that modelize the prefrontal cortex area and external input connection from other area of the brain.

The network is made of two neuron populations, excitatory and inhibitory, every neurons of both population receive a train of stimulations from the external population with a poisson distribution.


<img width="1000" alt="WorkingMemory_NetworkStructure" src="https://user-images.githubusercontent.com/93595122/160181322-468990e5-7f68-4a38-8191-dbdf2d7f7b9f.png">  Figure.1: The network contains an excitatory population and an inhibitory population. All neurons have three channels variables that modelize the state of the NMDA channels, AMPA channels and GABA channels.

References:

Neural dynamics textbook exercise on spatial memory: https://neuronaldynamics-exercises.readthedocs.io/en/latest/exercises/spatial-working-memory.html