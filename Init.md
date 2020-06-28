# Initialising your networks

First create your own class for the neural network. Then it is recommended to inherit the GenNet class. Example:

``class example : public GNN::GenNet<float>{
};``

**NOTE: The input layer of the network must be given a vector of an integral or floating point type**
The template type of the GenNet class is based on the type of data *within* the vector that will be passed to the input layer of the network.

This class must then have an override for the following pure functions:
setFitness