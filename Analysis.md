# A Note on Variables
There are five metrics (modularity, average shortest path, diameter, local efficiency, small world omega). Besides modularity metric, which is a whole brain measure, you need to look at each of those four metrics (average shortest path, diameter, local efficiency, small world omega) in 8 networks  (subcortical cerebellar, motor, medial frontal, frontoparietal, default mode, visual 2, visual 1, visual association) across four tasks, and across the four thresholds. 

Each variable can be broken down like so: taskThreshold_network_metric

# Determining significance
We derived the properties of functional networks by computing correlation matrices of signal between nodes (that is, how strongly correlated each node pair is). 

You can imagine that when you look at a network in its entirety, not all of these correlations will be meaningful. You don't want to keep and evaluate the weak correlations because if there isn't much of a relationship between nodes, they don't tell us much about the properties of the network. What you can do it to apply thresholds to keep and evaluate only the strongest connections between node pairs. 

First, we determined the top 10% of strongest connections between node pairs and evaluated network properties based on this data - But because this is such a conservative threshold, these connections might not reveal patterns of the network OR it might rival a pattern but you want to confirm its robustness. So next, we evaluated the top 16.67% of strongest connections between node pairs and determine whether those patterns persist OR new patterns emerge when there is more data. We calculated this at the 23% and 30% thresholds. 

Each of these thresholds will be important in determining whether results are significant. Results are considered reliable if they are significant across at least three consecutive thresholds for that network/task. 