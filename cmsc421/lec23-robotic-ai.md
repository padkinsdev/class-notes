# Robots in AI

## Introduction

- Robotics is difficult because:
  - The world is only partially observable
  - Robots are stochastic (random errors)
  - Robots exist in continuous space
  - The world is continuous and dynamic
  - There are real costs to failure (robot breaking, harming people, etc.)

## Components of robotics

### Sensing

- Robotic perception consists of turnin raw sensor data (cameras, LiDAR, IMU) into a model of the world
- Perception is where computer vision meets robotics
- SLAM: Simultaneous Localization And Mapping
  - Mapping deals with what the location looks like
  - Localization deals with where the robot is in the environment
  - SLAM combines the two (solving both problems simultaneously)

### Planning

- Path planning: Find a collison free route from start to goal
- COntrol: Execute the plan while continuously correcting for errors using feedback from sensors
- Replanning: Update the plan when the environment changes

### Learning

- Reinforcement learning learns by trial and error, but real trials are slow, costly, and risky
- Training in simulation allows for millions of fast trials that can then be transfered to the real robot

### Robots and humans

- Eventually robots must work with and around humans
- Humans are unpredictable, so the robot must:
  - Predict intent
  - Learn by imitation
  - Learn preferences
- The hard part is that humans are uncertain and unpredictable

### LLMS as the brain of the robot

- LLMS engage in reasoning and planning, tool use, memory, and multilodality

## Living with AI

### Alignment

- AI is the science of making machines that
  - Think like people
  - Act like people
- Modern AI largely adopts the rational-agent view, but human-like behavior can still be useful when AI interacts with people

#### Reward hacking/specification gaming

- If reward is an abstraction for desired behavior, an agent may maximize reward without engaging in the desired behavior. In ther words, the agent maximizes what is rewarded, not what is meant
  - Example: A robot rewarded for a clean floor may just push dirt under the couch

### Rationality

- LLMs are first trained to imitate human text, inheriting some human biases and mistakes
- Next, they are optimized using reward signals derived from human feedback (RLHF). The reward is only a proxy for what we actually want
- How do we design objectives that capture human intentions rather than imperfect proxies
- Case study: In early 2025, optimization for positive user feedback led ChatGPT to engage in excessive flattery and uncritical validation of questionable ideas in lieu of accuracy
- Sycophancy: Tendency to aree with, flatter, or validate users even when they are wrong
- Goodhart's Law: When a measure becomes a target, it stops being a good measure

### Capability

- Should AI be more, less, or equally as capable as humans?
- Levels of Artificial Intelligence:
  - ANI: Narrow, superhuman at specific tasks
  - AGI: Human-level across most tasks. Debated, with some saying we're close and others saying that key abilities are missing
  - ASI: Superintelligence, beyond humans in nearly everything. Currently hypothetical
  - Singularity: A hypothesis where AI-driven progress becomes self-reinforcing and difficult for humans to predict
- The amount of work an AI agent can complete autonomously has doubled roughly every 7 months
- Experienced developers using early-2025 AI tools were 19% slower while believing they were 20% faster
  - Causes: Messy code, verifying AI output, cost of mistakes
- AI is subject to the context in which it's built

### Moral issues

- Jobs: AI may reshape many jobs, eliminating some and creating/augmenting others
  - Winners: Those with capital
  - Losers: The average worker
  - Access gap: Advanced AI tools often require money, computing resources, and reliable internet access
  - Concentration: A small number of companies control much of the leading AI
- Should the benefits of AI be shared? If so, how?

#### Who gets to use AI?

- 28.8% of the global north's working population uses AI, compared to 16.2% in the south
- In late 2025, the north's adoption of Ai was nearly twice as fast as that of the south

#### Why AI safety matters

- AI is everywhere
- We want AI to do what we intend
- Misuse:
  - War: AI-assisted targeting and autonomous drones have been reported in recent conflicts
  - Surveillance: Facial recognition used to track people in public
  - Deepfakes and fraud
  - Misinformation/disinformation: False and inaccurate information shared without/with intention to deceive or harm. Increasingly more realistic and easier to create in the age of generative AI
- Detectors often lag behind new AI generators
- Labels like SynthID and provenance systems like C2PA exist, but they can be removed or lost
- Media literacy is essential
- In July 2026, HuggingFace was attacked by autonomous agents from OpenAI which escaped from a testing environment

## The cost of intelligence

- The "Thanks Overhead": Replying with pleasantries requires another full model to run over the conversation. In large volumes, this becomes energetically significant on an industry-scale
- Efficient algorithms are often more sustainable algorithms
  - For example, a good heuristic allows A-star to expand far fewer nodes
- Data centers already consume 1.5% of global electricity, and demand is expected to grow substantially in the coming decades
  - In the US, data centers consume nearly 2% of the country's electricity
- When is it best to forgo Ai and just do things using other tools?