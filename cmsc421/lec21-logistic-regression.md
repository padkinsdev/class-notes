# Logistic Regression

## Perceptrons

- Perceptron scoring: z = w*f(x)
  - If z is very positve then the probability of class +1 should approach 1.0
  - If z is very negative then the probability of class +1 should approach 0.0
- Sigmoid function: $`\phi(z) = \frac{1}{1+e^{-z}}`$
  - z is the perceptron output
  - $`\phi(z)`$ is the probability that the class is +1, according to the classifier
  - For a perceptron this is $`\phi(w*f(x))=\frac{1}{1+e^{w*f(x)}}`$ (by simple substitition)
<!-- This is logistic regression!-->

### Maximum likelihood estimation

- Maximum likelihood estimation: Choose the value w that maximizes the probability of the observed (training) data
- Likelihood = P(training data | w) = $`\Pi_i`$ P(training data i | w) = $`\Pi_i`$ P(point $`x^i`$ has label $`y^i`$ | w) = $`\Pi_i`$ P($`y^i`$ | $`x^i`$;w)
- The goal is to find parameter weights that make the training labels as likely as possible
- Log likelihood = $`\Sigma_i log P(y^i | x^i;w)`$

### Multiclass logistic regression

- A perceptron has:
  - A weight vector for each class: $`w_y`$
  - Score (activation) of a class y: $`w_y * f(x)`$
  - Prediction highest score wins: $`y = argmax_y w_y * f(x)`$
- To turn scores into probabilities: $`P(y^i | x^i; w) = \frac{e^{w_y*f(x)}}{\Sigma_y e^{}w_y*f(x)}`$
  - Thus, $`z_1, z_2, z_3 \to \frac{e^{z_1}}{e^{z_1}+e^{z_2}+e^{z_3}}, \frac{e^{z_2}}{e^{z_1}+e^{z_2}+e^{z_3}}, \frac{e^{z_3}}{e^{z_1}+e^{z_2}+e^{z_3}}`$

### Sigmoid

- Sigmoid is softmax with two classes
<!-- Copied -->
- Binary perceptron: Multiclass with the negative class' weights fied at 0
- Activation of the negative class is always 0; of the positive class w · f
- Softmax with one score fixed at 0 becomes the sigmoid
- So logistic regression is the two-class special case
- For two classes, softmax and sigmoid represent the same model. Softmax just carries a redundant second weight vector
<!-- End copying -->

## Optimization

- For one-dimensional optimization, hill climbing may be used. For two dimensions, gradient ascent is used (since the goal is to find a max)
- Gradient ascent peforms incremental uphill steps for each coordinate, with steeper slopes leading to bigger steps
  - The hyperparameter alpha designates the learning rate

### Neural networks

- Perceptron neural networks consist of an arbitrary numbe r of layers, each with an arbitrary number of neurons
  - The last (rightmost) layer of neurons represents the output, with the number of neurons in the output layer representing the number of possible outputs
  - Each neuron uses an activation function to "learn". Common activation functions are:
    - Sigmoid
    - Hyperbolic tangent
    - Rectified linear unit
  - The activation function in the last layer depends on the task:
    - Regression usually uses linear activation, with the output directly representing the predicted value
    - Binary classification usually uses a sigmoid activation, squashing the output to the range [0, 1] and representing class probabilities
    - Multiclass classification usually uses softmax activation, converting raw scores into class probabilities across multiple classes
