Welcome to the PSII fluorescence Monte-Carlo simulation wiki!

It's purpose is to simulate the induction of fluorescence with a time-step of 100us. It returns a plot of time-dependent fluorescence and PQ traces, and QA and QB traces in all their reduction states. 
![Examplary plot](https://github.com/LudwikBielczynski/Fluorescence-Monte-Carlo-simulation/blob/master/pictures/Monte%20carlo%20simulation%20examplary%20plot.jpeg)



At each time-step it follows the sequence:

1. check if the photon can be absorbed; perform the transition to the corresponding excited state node
2. as the probability for electron transfer to the QA is equal to 1, if the excited state leads to electron transfer to QA (node 1, 5 and 9) perform the transition to a corresponding QA- state instantly (node 2, 5 and 10)
3. if only one type of electron transfer is possible it check if it can be performed
4. if two electron transfers can be performed check if any transition can be made. Later check which transition is performed.
5. check if there is an excitation decay possible to be performed
6. if yes it check if a photon is fluoresced
7. check if the PQH2 (QB2-) diffuse from the QB pocket

The list of possible states of PSII (nodes), transitions (edges) are stored in a form of a graph.The transition scheme for the FluorescencePSIIsLayersLeafSimulatedTransitionsGraph.py:
![Transition Graph](https://github.com/LudwikBielczynski/Fluorescence-Monte-Carlo-simulation/blob/master/pictures/Monte%20carlo%20simulation%20only%20Scheme.jpeg)

The probabilities for transitions are taken from Lazar and Schansker, 2009 and addapted to the fixed 100us time-step as follows:
- P_ABS = photonFlux/leafArea * PSIIsize
- P_D = 1.0
- P_F = 0.3
- P_QA = 1.0
- P_QA' = 0.0
- P_QB = 0.35              
- P_QB' = 0.0175
- P_QB2 = 0.175
- P_QB2' = 0.0035
- P_PQ = 0.08
- P_PQ' = 0.005

The initial conditions selected for the simulation are as follows:
- number of PSII reaction centers = 1 000
- time-steps = 10 000
- size of PSII = 1
- layers = 1
- leaf area = 1 000
- photon flux = 1 000
- PQ number = 3 750 (based on Oja et al., 2011)