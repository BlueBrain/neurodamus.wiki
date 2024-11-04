A neuromodulatory (NM) spike event is implemented as illustrated below:

<img width="400" alt="Screenshot 2021-12-01 at 09 49 46" src="https://github.com/user-attachments/assets/5d3e9a0a-0ec8-4ba8-92e5-71dc0e84765e">

1. NM sends a spike
1. Post cell receives the spike at S1, S2 and S7
1. The synapse model at S1, S2, and S7 has to manage both presyanaptic spikes (nc_type = 0) and neuromodulatory spikes (nc_type = 10).
1. The neuromodulators influence one or more, but not all synapses from a PRE neuron (e.g., S3 is not changed)
1. The neuromodulators influence synapses coming from different neurons (e.g., S7 that comes from somewhere else)




