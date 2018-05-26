Table of Contents:

- [Gradient checks](#gradcheck)
- [Sanity checks](#sanitycheck)
- [Babysitting the learning process](#baby)
  - [Loss function](#loss)
  - [Train/val accuracy](#accuracy)
  - [Weights:Updates ratio](#ratio)
  - [Activation/Gradient distributions per layer](#distr)
  - [Visualization](#vis)
- [Parameter updates](#update)
  - [First-order (SGD), momentum, Nesterov momentum](#sgd)
  - [Annealing the learning rate](#anneal)
  - [Second-order methods](#second)
  - [Per-parameter adaptive learning rates (Adagrad, RMSProp)](#ada)
- [Hyperparameter Optimization](#hyper)
- [Evaluation](#eval)
  - [Model Ensembles](#ensemble)
- [Summary](#summary)
- [Additional References](#add)

## Learning

In the previous sections we've discussed the static parts of a Neural Networks: how we can set up the network connectivity, the data, and the loss function. This section is devoted to the dynamics, or in other words, the process of learning the parameters and finding good hyperparameters.

<a name='gradcheck'></a>

### Gradient Checks

In theory, performing a gradient check is as simple as comparing the analytic gradient to the numerical gradient. In practice, the process is much more involved and error prone. Here are some tips, tricks, and issues to watch out for:

**Use the centered formula**. The formula you may have seen for the finite difference approximation when evaluating the numerical gradient looks as follows:

$$
\frac{df(x)}{dx} = \frac{f(x + h) - f(x)}{h} \hspace{0.1in} \text{(bad, do not use)}
$$

