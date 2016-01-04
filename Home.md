Welcome to the PSII fluorescence Monte-Carlo simulation wiki!

The transition scheme for the FluorescencePSIIsLayersLeafSimulatedTransitionsGraph.py:
![Transition Graph](https://github.com/LudwikBielczynski/Fluorescence-Monte-Carlo-simulation/blob/master/2015.12.26%20Monte%20carlo%20simulation%20only%20Scheme.jpeg)

The simulation simulates the induction of fluorescence with a time-step of 100us. It returns a plot of time-dependent fluorescence and PQ traces, and QA and QB traces in all their reduction states. 

At each time-step it follows the sequence:

1. check if the photon can be absorbed; perform the transition to the corresponding excited state node
2. as the probability for electron transfer to the QA is equal to 1, if the excited state leads to electron transfer to QA (node 1, 5 and 9) perform the transition to a corresponding QA- state instantly (node 2, 5 and 10)
3. if only one type of electron transfer is possible it check if it can be performed
4. if two electron transfers can be performed check if any transition can be made. Later check which transition is performed.
5. check if there is an excitation decay possible to be performed
6. if yes it check if a photon is fluoresced
7. check if the PQH2 (QB2-) diffuse from the QB pocket
