# Watts-Strogatz Network and Infection Spread Simulation

This project explores the generation of Watts-Strogatz (WS) small-world networks and simulates disease dynamics using two different models. The entire analysis is implemented in a Python Jupyter Notebook using libraries such as `matplotlib`, `numpy`, and `networkx`.

## About The Project

The Watts-Strogatz (WS) model is a mathematical tool used to create graphs that resemble real-world networks. These networks are characterized by high clustering (like regular lattices) and short average path lengths (like random graphs)[cite: 5]. This project leverages the WS model to create a substrate for simulating how an infectious disease might spread through a population.

### Key Features

**WS Network Generator**: The project includes Python functions to create a Watts-Strogatz network with a specified number of nodes (`n`), initial degree (`k`), and rewiring probability (`p`).
**Static Network Analysis**: It provides code to visualize the generated network graph alongside its degree distribution, which helps in understanding the network's structural properties.
**Dynamic Infection Simulation**: A simulation where an infection spreads across a WS network whose structure is simultaneously evolving through edge rewiring at each time step.
**SIR Model Simulation**: An implementation of a classic Susceptible-Infected-Recovered (SIR) epidemiological model on a static WS network. This model tracks the state of each node as it moves from susceptible to infected, and finally to recovered.

## Simulations Explored

1. **Dynamic Network and Infection Spread**: This model visualizes the interplay between a changing network topology and disease propagation. It tracks the fraction of infected nodes, the average clustering coefficient, and the dynamic degree distribution over time. The analysis suggests that hubs (high-degree nodes) play a significant role in accelerating the spread of the infection[cite: 278].

2.  **SIR Model on a Static Network**: This model demonstrates a standard epidemic curve, showing the progression of an infection within a population. It visualizes the spread and recovery process across the network, with nodes changing state from susceptible to infected to recovered. A key output is a plot of the fraction of infected individuals over time, which shows the characteristic rise, peak, and fall of the infection until it is eradicated from the network.

## Visualizations

The notebook generates several plots and animations to illustrate the network dynamics and simulation outcomes:
* Static and dynamic network graphs with color-coded nodes indicating their state (e.g., susceptible, infected, or recovered).
* Degree distribution histograms for both static and dynamic networks.
*Line graphs that track the fraction of infected nodes and the average clustering coefficient over time.


## How to Use

To run the simulations and generate the visualizations, open the `.ipynb` file in a Jupyter Notebook environment and execute the cells sequentially. The document includes explicit instructions to "run the code to visualize" the different models