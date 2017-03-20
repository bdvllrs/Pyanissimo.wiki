You can use the LSTM Class for any project needing a LSTM neural network. For instance, `ex/binary.py` uses the class to count in binary. Here is a little documentation to learn how to use the class.

# LSTM
The class LSTM allows you to create quickly a neural neutwork as the methods train and predict are available out of the box. 
Start your project by importing `LSTM.py` then create an new LSTM object representing your network:

``` Python
from LSTM import LSTM
nb_inputs = 10
learning_rate = 0.9
debug = True
Network = LSTM(nb_inputs, learning_rate, debug)
```
The LSTM object takes 3 arguments 
- the number of input of your network (i.e. the number of neurons)
- the learning rate (this can be redifined later on)
- a debug mode if true, the class will print several indications on the progress.

When you initialize the class, an input layer (of `nb_inputs` neurons) is automatically created.
You now have to add layers to your network.

## Adding layers

Two types of layers are available : 
- Simple layer (corresponding to a simple perceptron layer)
- LSTM Layer

### Simple Layer
To add a simple layer, simply call the `add_simple_layer` method.
It takes 3 positionnal arguments : 
- `length` meaning the number of neurons
- `weights` the initial weights to attribute to the layer (by default, random weights are attributed). It must be of size 
``` 
nb_neurons_of_previous_layer * nb_neuron
```
- `biases` initial biases (by default random biases are attributed) of size `1*nb_of_neurons`
The method also take keyword arguments : 
- `activation_function` by default a sigmoid but you can precise `tanh` to use a hyperbolic tangent or `softmax`.

### LSTM Layer
Same as a simple layer, use the `add_lstm_layer` method. It takes the same arguments. The only difference is the weights to give the network have a different size: 
It must be a dict with the following keys: 
- `Uf` (forget weights for the inputs)
- `Wf` (forget weights for the previous time)
- `Ui` (input weights for the inputs)
- `Wi` (input weights for the previous time)
- `Uo` (output weights for the inputs)
- `Wo` (output weights for the previous time)
- `Uc`
- `Wc`

And for the biases: 
- `bf`
- `bi`
- `bo`
- `bc`


## Adding callbacks
You can also add callbacks that will be called during the training. 
By default 2 callbacks are provided and takes an only argument `period` which is the `period` when they are called.

### `add_progress_callback` 
This callback allows you to know the progress of the training.
It will print something like : 
```
10% exécuté, erreur : 100
```
Meaning 10% executed, cost: 100.

### `add_snapshot_callback`
It will save snapshot of the weights and biases every `period` iterations. (Make sure to have a `/data/snapshot` folder if you are using this callback).

### Add your own callback
The `add_callback` method allowes you to add your own callback. It takes 2 arguments: 
- a callback function
- the `period`.

The callback function must take 4 arguments: 
- the current cost of the network
- the output given by the network 
- the number of iterations that already happened
- the total number of iterations.

## Initilize your network

Before being able to train or predict anything, you need to initilize the graph. Indeed, we use theano so we need to compile down every function.
To initialize the network, just call: 
``` Python
LSTM.init_graph()
```

## Train your network
Just call the `train` method with the following arguments: 
- `x_train` your training set (of size `N*T*nb_inputs` where N is the number of examples, T is the the time (LSTM layers work through time) ans nb_inputs is the numberof neurons of your input_layer (you know, the one you gave directly into the init method).
- `y_train` your expected outputs (same size as `x_train`)
- `epochs` number of epochs

That all.

## Predict
Use the `predict` method taking the following arguments:
- `x` first input
- `stop_condition` the output you expect at the end (if you don't have one, just plug in `[]`)
- `max_temps` the number of iterations to do if `stop_condition` is not realised.

## Saving and loading weights
We use pickle to save and load the weights. To save the current weights, just call: 
``` Python
LSTM.load_weights('/path/to/weights')
```
And to save them: 
``` Python
LSTM.save_weights('/path/to/weights')
```

## Some examples ?
Just see `ex/main.py` or `ex/binary.py`.