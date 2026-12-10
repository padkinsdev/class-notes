# Neural Networks and Applications

## Neural network properties

- Universal function approximator theorem: A two-layer neural network with a sufficient number of neurons can approximate any continuous function to a desired accuracy
  - However, there is a danger of overfitting

### Training neural networks

- Training the neural net is just like logistic regression: $`\max_w ll(w) = \max_w \Sigma_i \log P(y^{(i)} | x^{(i)}; w)`$
  - ll is log likelihood
  - w just happens to be much larger vector
  - Essentially the log likelihood is maximized with gradient ascent
- In practice:
  1. For each input in the training (sub)set x, predict a classification y using the current weights
  2. Compare predictions with true y values using a loss function
  3. Use a numerical method like gradient descent to minimize loss

#### Log loss function

- The loss function is a measure of how far off the model is, and is a function of the weights
- Log loss for binary classification is $`- \Sigma_i y_i \log(p_i) + (1+y_i) \log(1-p_i)`$
- There are a number of frameworks that handle the gradient descent (automatic differentiation) that log loss is used for
- Maximizing log likelihood can lead to w growing very large. To mitigate this, add an objectve term to penalize weight magnitude, i.e. $`- \Sigma_i y_i \log(p_i) + (1+y_i) \log(1-p_i) - \frac{\lambda}{2} \Sigma_j w_j^2`$

#### Overfitting

- To avoid overfitting, stop early rather than waiting for perfect training data representation

## AI across domains

### Image recognition

- Rather than creating a neural net that takes in every pixel of an image simultaneously, one may add a convolutional layer, or filter that slides across the image, detecting a local pattern
  - The same filter is used everywhere, so the detector works anywhere in the image
  - Even better, have multiple such filters simultaneously scan the image
  - Early layers detect edges and colors, middle layers detect textures and parts, and later layers detect objects and faces, akin to the human visual system's perception hierarchy
- The first convolutional neural network to outperform hand-engineered image recognition approaches was AlexNet in 2012
- This approach can be used for real time detection, 3D reconstruction from photos, etc.
- Variation in environmental conditions can make computer vision complex

### Language models

- Early language models used stattitics, e.g Markov chains
- Later models used neural networks, transforming words into feature vectors
- The modern approach is to use transformers

#### How language models work

- Tokenize: Split text into pieces
- Embed: Convert each token into a learned feature vector
- Predict: The transformer computes the probability of the next token
- Repeat: Append the token and predict again. Eventually a full answer is generated
- Word embeddings cluster words with similar meanings in the feature space
  - In a sense, one may perform algebra on the words in vector space
- With self-attention, the token itself determines which other tokens are relevant using a context window

##### Transformers for images

- Vision transformers split the image into small patches, treat patches like tokens in a sentence, and use transformer attention to learn relationships between image regions
- Zero shot classification (for working with images *and* text): Embed the image and candidate sentences. Pick the closest. New labels need no retraining.
- Modern multimodal AI uses shared representations so that language can guide vision models and vison can inform language models

### Foundation models

- A very large model trained on massive and diverse data
- Learns general-purpose features and representations that transfer across many tasks
- Can be adapted using prompting, fine-tuning, or additional tuning
- This represents a fundamental shift from "one model per task" to "one model, many tasks"
  - GPT-3 roughly marked the turning point
- Built using the same core ideas (layers, backpropagation, gradient descent), but trained on billions of parameters and trillions of words

### Where it fails

- Adversarial examples: Adding slight noise to an image can radically change a model's prediction/output, but a human doesn't notice a difference
  - Decision boundary: Calssifiers separate classes with a boundary. A tiny, carefully chosen perturbation can push an input across it
  - Robustness: Predictions should remain stable under small, irregular changes
  - Adversarial training: train on perturbed examples to make models harder to fool
- High accuracy doesn't equate to human-like understanding
  - Networks learn whatever patterns separate the training data, not necessarily the ones we intended
  - Robustness and safety must be tested, not assumed
- Bad (e.g. unrepresentative) data makes innaccurate models!
  - Similarly, big data is not necessarily unbiased data
- Prompt injection aims to hijack a model's behavior by passing instructions through untrusted data
- Red-teaming: Deliberately trying to trick the AI into unsafe or unintended behavior to identify the model's weaknesses
- Extreme overfitting leads to memorization, which can present privacy and security risks if sensitive data is memorized and later divulged to a malicious party

### Where it excels

- At one point computers were used to brute-force test cases for theorems, now they develop the theorems themselves
- In 2025, GPT-4.5 passed the Turing test, being predicted as human more often than actual humans
  - Whether this represents actual intelligence is a philosophical question

## Terms

- Automation bias: Overly trusting an AI recommendation even when it's wrong
- Accountability gap: A machine can't take accountability for a mistake
- Human-in-the-loop: A human reviews or approves decisions before action is taken
- Human-on-the-loop: A human monitors the system and intervenes when necessary
