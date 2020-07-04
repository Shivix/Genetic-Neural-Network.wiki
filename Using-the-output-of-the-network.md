# Using the output of the network

The last ( eg. the .back() ) layer in the network's layerVec is the output layer. This is what you will plug into whatever the network is "learning" to do. To assist in using the correct output, the orderOutput() function may be of use. This will sort the output neurons in descending order so that 
```
cpp neuronVec[0] 
```
will be the neuron with the highest value.