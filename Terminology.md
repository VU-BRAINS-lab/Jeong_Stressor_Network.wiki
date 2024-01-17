# General Terminology
* Node - brain region
* Edge - connectivity between nodes

# Metrics
## Average Shortest Path
* On average, it characterizes the shortest path to get between two nodes in network space
* Lower Average Shortest Path - Neural signals travel a shorter distance (i.e., information travels quicker)
* Greater Average Shortest Path - Neural signals travel a longer distance (i.e., information travels slower)

## Diameter
* It is like the inverse of average shortest path length, maximum distance between the pair of vertices; To find the diameter of a graph, first find the shortest path between each pair of vertices. The greatest length of any of these paths is the diameter of the graph.
* Lower Diameter - the greatest length of any of the paths is short
* Greater Diameter - the greatest length of any of the paths is long

## Local efficiency
* Local fault tolerance; characterizes how well information is exchanged by a node's neighbors when the node is removed
* Lower Local Efficiency - the network has a hard time recovering and exchanging information if a node is theoretically removed
* Greater Local Efficiency - the network can recover and still efficiently exchange information if a node is theoretically removed

## Small Worldness
* The degree to which the nodes connects together; the distance between pairs of nodes is small relative to the total number of nodes in the network
* Lower Small Worldness - randomly connected to each other, but they arent really purposeful or connected for function
* Greater Small Worldness - creating a small world, they are highly interconnected. This helps with quick information exchange

## Modularity
* Measure of the strength of division of a network into modules
* Lower Modularity - Sparsely connected nodes within a module; do not form a clear pattern of interconnectedness
* Greater Modularity - High degree of connectedness within a module

# Shen-268 Atlas Networks
* Shen-268 Atlas - Atlas premapping where networks in the brain lie based on group level patterns of statistical similarities in brain region dynamics
* Subcortical cerebellar - Motor and perceptual timing, emotional regulation and sensory integration
* Motor - Planning, control, and execution of voluntary movements
* Medial Frontal - Monitoring behavior, detecting errors, processing, decision making, representing and integrating social and affective information
* Frontoparietal - Coordinates flexible goal-driven behavior; interacts with and alters other functional brain networks
* Default mode - Active when a person is not focused on a task and the brain is at wakeful rest
* Visual 1 - v2-5 higher order vision
* Visual 2 - v1/primary visual cortex
* Visual Association - Visual signals are further interpreted and given additional meaning

# Task
* Rest - Brain activity in absence of a task
* Monetary Incentive Delay - Task of reward processing, probes aspects of anticipation and motivation
* Emotional N-back - Probes working memory and emotion regulation processes
* Stop Signal task - Inhibition and impulse control

# Thresholds
* You can imagine that when you look at a network in its entirety, not all these correlations will be meaningful. You don’t want to evaluate the weak connections because if there isn't much of a relationship between the nodes, they don't tell us much about the properties the network. What you can do is applied thresholds to keep and evaluate only the strongest connections between node pairs:
* Thresholds - 10%, 16.67%, 23%, 30% - top percentage of connections kept and evaluated during analysis of network properties
* Properties of functional networks were derived by computing how strongly correlated each node pair was