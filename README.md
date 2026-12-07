# Probability Lab: Monte Carlo Dice Simulation

A Python-based probability simulation that uses **Monte Carlo methods**, **NumPy**, and **Matplotlib** to investigate the probability distribution of the sum of two fair six-sided dice.

## Project Objective

The objective is to simulate 100,000 rolls of two fair six-sided dice and investigate how closely the experimental results match theoretical probability.

The central question is:

**How frequently does the sum of two dice equal 7?**

## Mathematical Foundation

Each die has six possible outcomes. Therefore, rolling two dice produces:

$$
6 \times 6 = 36
$$

equally likely outcomes.

There are six possible combinations that produce a sum of 7:

- (1, 6)
- (2, 5)
- (3, 4)
- (4, 3)
- (5, 2)
- (6, 1)

Thus, the theoretical probability is:

$$
P(\text{Sum}=7)=\frac{6}{36}=\frac{1}{6}
$$

$$
P(\text{Sum}=7)\approx 0.16667
$$

## Methodology

The simulation uses Python and NumPy to:

1. Generate 100,000 random outcomes for the first die.
2. Generate 100,000 random outcomes for the second die.
3. Calculate the sum of both dice for every experiment.
4. Count the number of times the sum equals 7.
5. Calculate experimental probability.
6. Compare experimental probability with theoretical probability.
7. Calculate the mean, variance, and standard deviation of the dice sums.
8. Calculate the frequency and probability distribution for all possible sums.

A fixed random seed (`42`) is used to make the simulation reproducible.

## Visualizations

The project generates three visualizations:

### 1. Frequency Distribution

Displays how frequently each possible sum (2 through 12) occurs in the simulation.

### 2. Probability Convergence

Tracks the cumulative experimental probability of obtaining a sum of 7 as the number of dice rolls increases, alongside the theoretical probability of 1/6.

### 3. Experimental vs Theoretical Probability

Compares the simulated probability of every possible dice sum against its theoretical probability.

## Technologies Used

- **Python** – Programming language
- **NumPy** – Random number generation, numerical calculations, and statistical analysis
- **Matplotlib** – Data visualization

## Installation and Execution

Clone the repository:

```bash
git clone https://github.com/Nithan-002/probability_lab.git
```

Navigate into the project directory:

```bash
cd probability_lab
```

Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install the required libraries:

```bash
python -m pip install numpy matplotlib
```

Run the simulation:

```bash
python3 dice_simulator.py
```

## Project Scope

This initial release covers:

- Monte Carlo simulation
- Experimental and theoretical probability
- Frequency and probability distributions
- Mean, variance, and standard deviation
- Cumulative probability convergence
- Statistical visualization

## Visualizations

### 1. Frequency Distribution
![Frequency Distribution](graphs/frequency_distribution.png)

### 2. Probability Convergence
![Probability Convergence](graphs/probability_convergence.png)

### 3. Experimental vs Theoretical Probability
![Probability Comparison](graphs/theoretical_vs_experimental.png)

## Future Improvements

Planned extensions include:

- Biased dice simulations
- Conditional probability experiments
- Expected value investigations
- Rare-event simulations
- Additional probability experiments

---

**Author:** Nithan

**GitHub:** [Nithan-002](https://github.com/Nithan-002)