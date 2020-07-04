# Initialising your networks

First create your own class for the neural network. Then it is recommended to inherit the GenNet class. Example:

```cpp
class example : public GNN::GenNet<float>{
};
```

**NOTE: The input layer of the network must be given a vector of an integral or floating point type**
The template type of the GenNet class is based on the type of data *within* the vector that will be passed to the input layer of the network.

The constructor for the class must also be inherited from the GenNet class with the parameters set based on the size of the network and generation that you desire.

```cpp
example(std::vector<float> *input) : GenNet(input, 4, 20, 10){ 
}
```

The parameter of YOUR class must contain a vector which will also be given as a parameter for the base class. (See 'input' in example)