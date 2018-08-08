### What is the objective of Talos? 

To help Keras users, without changing their current workflow, develop well generalizing hyperparameter configurations that yield state-of-the-art prediction results for any prediction challenge. 

### What is the Talos vision? 

Talos is built from the first line of code with one strategic objective in mind; to provide an abstraction layer for the next progression in artificial intelligence workflow. Whereas optimization solutions generally focus on a given optimization problem as an end in itself, Talos is built as a building block that allows optimizing itself. In other words, allowing hyperparameter optimization optimization.

### How much I have to change the way I work with Keras models? 

Replace the hyperparameter inputs (e.g. 'adam') with a reference to a dictionary (e.g. params['optimizer']) is the only notable change. See the [Iris Example Model](https://github.com/autonomio/talos/blob/dev/examples/iris.py) for a better understanding how Talos can be incorporated to your Keras workflow.

### Why is it important to have a single objective metric for model evaluation? 

### Can I use other models or only Keras? 

Talos is built 100% focused on Keras models. This allows us to provide a system that appreciates Keras workflow in the way of changing the way you work with your models the absolute minimum. 

### Can I use other backends or only Tensorflow?

Because of the way Keras wraps several backends, including Theano and Keras, it's possible to use any backend supported by Keras. Note that there is one Tensorflow specific parameter (for clearing the tf graph) which would obviously not work.