![Title Image (Octree Max Depth 3 with 100-ish objects)](https://i.imgur.com/ESrwThw.png)

# Introduction
Space partitioning, concerning game and simulation development, has often been associated with collision detection, which owes its growth due to its involvement in computer graphics. A camera's view frustum is the most infamous example of this — it culls (or rather does not render) objects that are outside this frustum and thus saves processing power.

Many of the common partitioning systems are hierarchical data structures or trees. These trees divide space, often recursively, and sort points into the sub-spaces. This allows more efficient searching for a particular point in the tree, which can be expanded to a ray passing through the tree and narrowing down where it intersects, without causing a test with every single point in the tree. For example, in big O notation, this would mean reducing complexity from O(n^2) to O(log n) in respect to the number of points. In regards to collision detection, the data structures can be used to store points or objects with a size and a position in space and determine if there is a possibility for a collision between two of these objects. This is known as broad-phase collision detection and is the topic of the paper.

This paper will be exploring and comparing a few of the most commonly known space partitioning trees, such as the Octree, the K-dimensional tree, and the Binary Space Partitioning tree. 

**Evaluation Proposal:** Comparison of spatial partitioning techniques for use in collision detection.

## Justification <cite the ever-living shit out of it>
Space partitioning is not an oft important topic in collision detection & physics in recent years (or perhaps the last decade) due to the topic being considered solved due to existing methods being very optimized already, and due to physics and related calculations being offloaded to the GPU, the ever-increasing powerhouse. This has been demonstrated by NVIDIA PhysX and Havok Physics, two of the most prominent physics engines available. (Karras, 2019; Harada, n.d.)

However, space partitioning is still relevant, even in GPU calculations, as one of the space partitioning's strengths is that tree traversal can be parallelized, and therefore offloaded to the GPU as well. This allows partitioning techniques to be used in areas such as physics and graphics. The most notable topic currently is ray-tracing.

# References
## Topic
* Glass, K. (2005). *Analysis of Broad-Phase Spatial Partitioning Optimisations in Collision Detection.*
* Ericson, C. (2004). *Real-Time Collision Detection (The Morgan Kaufmann Series in Interactive 3-D Technology)* (HAR/CDR ed.). CRC Press.
## Specific
* Karras, T. (2019, June 4). *Thinking Parallel, Part I: Collision Detection on the GPU.* NVIDIA Developer Blog. https://developer.nvidia.com/blog/thinking-parallel-part-i-collision-detection-gpu/
* Harada, T. (n.d.). *Chapter 29. Real-Time Rigid Body Simulation on GPUs.* NVIDIA Developer. https://developer.nvidia.com/gpugems/gpugems3/part-v-physics-simulation/chapter-29-real-time-rigid-body-simulation-gpus

# Background
An octree is a 3D tree structure, whose children (or nodes) are exactly 8 in number. Octrees and their nodes distinctly have a bounding volume associated with them, almost always an axis-aligned bounding box. An octree splits into nodes along x-, y-, and z-axis. A k-dimensional tree could be considered a generalization of the octree and a specialization of a binary space partitioning (BSP) tree. Traditionally, it splits into two nodes along a principal axis and its children split along the next canonical axis (x-axis -> y-axis -> z-axis). According to tradition, the first axis it splits along is the x-axis, though after that the axis can be any of the *k* dimensions. Binary space partitioning trees, like the previous tree structures, can recursively divide itself. Unlike the k-d tree, the BSP tree can do so along any axis, however, its process of choosing that axis or even a position in space to do that is highly dependent on the developer or platform. This selection is called a partitioner or heuristic.

## Other Tree Structures
This topic explores only specifically the region-based octree, the traditional k-d tree, and the BSP tree. Other famous techniques to partition space that exist but will not be discussed are the Bounding Volume Hierarchy (BVH), the loose and linear octrees, the uniform grid, and the R trees.

# Methods
The aim is to compare how effective the Octree, K-d tree and BSP trees are against each other. Outside of inherent behaviour, such as how a tree splits, there are a few other avenues to compare: 
* How does changing the depth of a tree affect their performance? 
* How does a tree's performance hold up when more objects need to be handled?

A tree's performance could be measured by how much time it takes to build the tree, insertion and query times, and so forth. For these tests, the time it takes to calculate the possible collisions, i.e create a list of collision pairs, and how many collision pairs will be the performance measuring statistics. They showcase the difference between the heuristics and their effectiveness.

## Software & Hardware
The simulation was built using C++17 for the source code and the Open Graphics Library (OpenGL) version 3.3 with the Core Profile and several related libraries, such as GLAD to load the OpenGL libraries, the GL Framework (GLFW) for input, a window, rendering context, and a timer. OpenGL was used for rendering visuals to develop the components of the simulation.

The tests were performed on a single CPU core.

The machine the tests were performed had the following technical specifications:
* i7-9750H (2.60GHz, 6 Cores, 12MB Cache)
* NVIDIA GeForce RTX 2060 (6GB VRAM)
* 16GB DDR4 2666MHz

## Implementation
<img src="https://i.imgur.com/8WwJAYr.png" alt="Octree Implementation (Depth Level 3)" width=33%>

*Figure 1. Octree Implementation (Depth Level 3)*

All three trees were implemented with a generic structure to ensure fairness and test code consistency. Trees are rebuilt every frame with the colliding objects insert as part of the building process. Trees stop splitting once either the numbers objects inserted is either 0 or 1 or the trees reach their maximum allowed depth. Depth is limited for two purposes: so that objects are smaller than the nodes they inhabit and as part of testing. Objects that inhabit the border between nodes of a tree are placed in all intersecting nodes to prevent objects can only inhabit leaf nodes. Each tree or rather root node is initially implemented as an axis-aligned bounding box (AABB).

<img alt="K-d tree Implementation (Depth Level 7)" src="https://i.imgur.com/DoAyP6R.png" width=33%>

*Figure 2. K-d tree Implementation (Depth Level 7)*

The octree used was region-based: an octree with a defined centre point, whose node mimic the root node. The octree is implemented recursively - it holds pointers to its children who are of the same type. The k-d tree was implemented similarly to the octree in that it stores its nodes as itself, except that its splitting heuristic relies on the traditional method.

<img alt="BSP tree Implementation (Depth Level 7)" src="https://i.imgur.com/mwEwM7u.png" width=33%>

*Figure 3. BSP tree Implementation (Depth Level 7) — the boxes are supposed to be splitting planes. **Disclaimer: debug rendering***

The BSP tree deviates by not splitting along a principal axis in the beginning. Instead, it sorts the objects provided to it based on the distance of the objects of a reference point, in this case, the root node's axis-aligned bounding box's minimum bounding point, then takes the two farthest objects from each other and splits along the axis generated by their difference in position and that axis's middle point. This method might allow for the BSP tree to split without using an object as the reference point and guaranteeing that the object will be in both nodes at once, and following the previous rule that every object is sorted in a leaf node. This method is highly experimental, and the results could indicate its ineffectiveness, as a BSP tree is only as effective as its heuristic.

## Simulation
The simulation consists of the tree's AABB serving as a cage for an increasing number of spheres up to 1000, where the spheres are given a random position, direction, and constant velocity within the cage. On collision with cage, the spheres bounce off, never leaving the cage. Their velocity relative to the axis they collide with is reflected and their position is clamped with the box. On collision with one another, the spheres also bounce off each another, reflecting their velocities.

Tests are run for 2000 frames each and the simulation advances 50 frames per second. For the first 1000 frames, a sphere is created with the outlined process above. Each frame the time required to calculate possible colliding pairs of spheres and the resulting amount of collision pairs is recorded, and the end of each test, the results and parameters used, in this case, tree type and depth, are output to a comma-separated value (CSV) file for further refinement and interpretation. All tests are run with no rendering enabled save for using the console for tracking which tests are completed and how well they are proceeding and the window provided by GLFW for manually the simulation and the use of a timer to track the time for collisions tests.

# Results
Preliminary data, not shown here, and similar papers indicate that depths 3 and 7 are ideal for testing the trees shown here. Additionally, the trees will be compared against a base data set — in terms of the paper, it is an octree with a maximum depth allowed of 0, which results in one cell comparing every object against every other, in this case, O(n^2) complexity.

## A Problem
![Collision Pairs Calculation Time | Hell](https://i.imgur.com/IWoebTE.png)
*Figure 4. Collision Pairs Calculation Time*

As Figure 4 demonstrates, the data gathered forms a jagged pattern and thus some results are obscured in part due to the graphing software. According to others, these results could be smoothed if the number of tests was not limited, and that the data would be improved via averaging several similar-resulting tests with identical parameters. <cite>

For future graphs, some trees will be omitted for clarity.

## Collision Calculation Time
![Collision Pairs Calculation Time at Depth 3](https://i.imgur.com/kvTENpk.png)

*Figure 5. Collision Pairs Calculation Time at Depth 3*

Figure 5's results indicate that at depth 3 the octree beats out the base implementation, the k-d tree, and the BSP tree in terms of calculation time. Of note is that both the base implementation and the BSP tree at this depth have their date end early. This is due to the simulation becoming too slow to be run. This was an optimization made to prevent wasting time on an unresponsive piece of code, due to the expected results automatically qualifying it as worse than its peers.

![Collision Pairs Calculation Time at Depth 7](https://i.imgur.com/N2YE4g5.png)

*Figure 6. Collision Pairs Calculation Time at Depth 7 — Base, Octree, K-d tree*

![Collision Pairs Calculation Time at Depth 7](https://i.imgur.com/uqbC5xl.png)

*Figure 7. Collision Pairs Calculation Time at Depth 7 — K-d tree, BSP tree*

At depth 7, the previous situation at depth 3 is similar but flipped — the octree is unresponsive, whereas the BSP tree holds up, but k-d tree beats it out.

The only tree type to survive at both depths is the k-d tree. 

![Octree at depth 3 versus K-d tree at depth 7](https://i.imgur.com/dfc9lCK.png)

*Figure 8. Octree at depth 3 versus K-d tree at depth 7*

Comparing the octree and k-d tree at their respective best available depths yields the octree as the winner in terms of collision pair calculation time.

## Collision Tests
![Collision pairs at depth 3](https://i.imgur.com/RTFd5Cg.png)

*Figure 9. Collision pairs at depth 3*

The number of potential collisions is the other metric that would ideally be as low as possible. Figure 9 demonstrates the quadratic complexity of testing one object against the other, and as such, the base tree becomes unresponsive around frame 750. The BSP tree fairs no better at frame 1250. The octree beats out the k-d tree quite considerably here as well.

![Collision pairs at depth 7](https://i.imgur.com/TVLOwsd.png)

*Figure 10. Collision pairs at depth 7*

At depth 7, similar results to calculation time occur: octree at that depth quits, k-d tree beats out BSP.

![Collision pairs](https://i.imgur.com/H17maWu.png)

*Figure 11. Collision pairs*

In perspective, Figures 11 shows that the amount of collision tests by the binary trees with low depth is much lower than those with high depth, which falls within expectations. It additionally displays that the number of collision tests by the octree at depth 3 and the k-d tree at depth 7 is drastically lower than any of their counterparts.

![Collision pairs | Octree 3 versus K-d tree 7](https://i.imgur.com/Kvxoeew.png)

*Figure 12. Collision pairs | Octree 3 versus K-d tree 7*

Comparing the two directly, the octree appears to overcome the k-d tree more than twice.

# Discussion & Conclusions
The data demonstrates a few key points: the octree at depth 3 is the most efficient algorithm, but at different depths available the k-d tree is the most adaptable of the three presented algorithms, and that the BSP tree is the most unreliable of them all. Though it is conjecture if its results would improve drastically had there been more tests conducted and its data averaged out. Another possible reason for its flunk could be the heuristic method used and therein lies its unreliability. Further testing with this specific algorithm could be conducted.

Another discussion point would be the implementation of the k-d tree. Its nodes, like the octree's, are AABBs. If its internal representation is similar to the octree, could it be that k-d tree with sufficient branching emulate the octree, i.e. allowing a maximum depth that would allow it to reach a leaf node amount equal to just the leaf nodes of a depth 3 octree?

Circling back to the questions posed earlier: 
#### How does changing the depth of a tree affect their performance? 
The octree can only be negatively affected by the rising depth. Eventually, it is unable to either be rebuilt or calculate quick enough. The binary trees greatly benefit from higher depth, and some can perform whereas they could not before. Higher depth improves the trees' building, insertion, and calculation time significantly.

#### How does a tree's performance hold up when more objects need to be handled?
The octree, based on the data, seems virtually unaffected by the number of objects, whereas the binary trees' results increase logarithmically with the number of objects, which is much better than the quadratic complexity of the base implementation.

In conclusion, if a higher octree depth can be supported, it is the more efficient solution. Otherwise, if that is unavailable, or a structure that can operate on all depths is preferable, then a k-d tree is a clear choice. The results on the BSP tree remain inconclusive but lesser still than the k-d tree.

# Additional Resources
## Video Recording of Performed Demos
[![Video Title](http://img.youtube.com/vi/yTdDMxCpavI/0.jpg)](http://www.youtube.com/watch?v=yTdDMxCpavI "Spatial Partitioning Demo with various Trees and Depths | Octree, K-D Tree, & BSP Tree.")

## Download & Source 
[Build & Results](https://github.com/SlaggyWolfie/slaggy-engine/releases/tag/sp-v0.2)

[Source](https://github.com/SlaggyWolfie/slaggy-engine/tree/sp-v0.2)