# A Note on Metric Variables
There are five metrics (modularity, average shortest path, diameter, local efficiency, small world omega). Besides modularity metric, which is a whole brain measure, you need to look at each of those four metrics (average shortest path, diameter, local efficiency, small world omega) in 8 networks  (subcortical cerebellar, motor, medial frontal, frontoparietal, default mode, visual 2, visual 1, visual association) across four tasks, and across the four thresholds. 

Each variable can be broken down like so: taskThreshold_network_metric

For example, if you are looking at
* average shorted path
* at rest
* in each of the networks and
* at threshold 10
these are your variables:
r10sc_asp, r10mot_asp, r10mf_asp, r10fp_asp, r10dm_asp, r10v1_asp, r10v2_asp, r10va_asp
where r identifies the task (rest); 10 identifies the threshold (10); sc (subcortical cerebellar), mot (motor), mf (medial frontal), fp (frontoparietal), dm (default mode), v1 (visual 1), v2 (visual 2), va (visual association) identify the networks; and asp identifies the metric (average shortest path)

Substitute out any of these to analyze a different network/task/threshold combo - for example, local efficiency in the default mode network during then back at threshold 30 would be n30dm_le

**On the code page, there is an excel with all of the variables and what they mean listed out**

# Determining significance
We derived the properties of functional networks by computing correlation matrices of signal between nodes (that is, how strongly correlated each node pair is). 

You can imagine that when you look at a network in its entirety, not all of these correlations will be meaningful. You don't want to keep and evaluate the weak correlations because if there isn't much of a relationship between nodes, they don't tell us much about the properties of the network. What you can do it to apply thresholds to keep and evaluate only the strongest connections between node pairs. 

First, we determined the top 10% of strongest connections between node pairs and evaluated network properties based on this data - But because this is such a conservative threshold, these connections might not reveal patterns of the network OR it might rival a pattern but you want to confirm its robustness. So next, we evaluated the top 16.67% of strongest connections between node pairs and determine whether those patterns persist OR new patterns emerge when there is more data. We calculated this at the 23% and 30% thresholds. 

Each of these thresholds will be important in determining whether results are significant. Results are considered reliable if they are significant across at least three consecutive thresholds for that network/task. 

# Hierarchical Modeling of Environmental Stressors
For detailed description on item selection/adjustment, exploratory and confirmatory modeling of environmental stressors, refer to codes and description in [Jeong_Environmental_Bifactor](https://github.com/VU-BRAINS-lab/Jeong_Environmental_Bifactor)