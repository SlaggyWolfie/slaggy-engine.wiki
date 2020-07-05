![Title Image (Octree Max Depth 3 with 100-ish objects)](https://i.imgur.com/ESrwThw.png)

# Introduction
Space partitioning, in relation to game and simulation development, has often been associated with collision detection, which owes its growth due to its involvement in computer graphics. A camera's view frustum is the most infamous example of this — it culls (or rather does not render) objects that are outside this frustum and thus saves processing power.

Many of the common partitioning systems are hierarchical data structures or trees. These trees divide space, often recursively, and sort points into the sub-spaces. This allows more efficient searching for a particular point in the tree, which can be expanded to a ray passing through the tree and narrowing down where it intersects, without causing a test with every single point in the tree. For example, in big O notation, this would mean reducing complexity from O(n^2) to O(log n) in respect to the number of points. In regards to collision detection, the data structures can be used to store points or objects with a size and a position in space and determine if there is a possibility for a collision between two of these objects. This is known as broad-phase collision detection and is the topic of the paper.

This paper will be exploring and comparing a few of the most commonly known space partitioning trees, such as the Octree, the K-dimensional tree, and the Binary Space Partitioning tree. 

**Evaluation Proposal:** Comparison of spatial partitioning techniques for use in collision detection.

## Justification <cite the ever-living shit out of it>
Space partitioning is not an oft important topic in collision detection & physics in recent years (or perhaps the last decade) due to the topic <using my own words here, need to replace> considered solved due to existing methods being very optimized already, often in the early 2000s, and due to physics and related calculations being offloaded to the GPU, the ever-increasing powerhouse. This has been demonstrated by NVIDIA PhysX and Havok Physics, two of the most prominent physics engines available. 

However, space partitioning is still relevant, even in GPU calculations, as one of the space partitioning's strengths is that tree traversal can be parallelized, and therefore offloaded to the GPU as well. This allows partitioning techniques to be used in areas such as physics and graphics. The most notable topic currently is ray-tracing.

# Background
## Octree
## K-dimensional Tree
## Binary Space Partitioning Tree
## Others, not discussed
### Grid
### Bounding Volume Hierarchies
### Loose Octrees

# Methods
## Goals
The aim is to compare how effective the Octree, K-d tree and BSP trees are against each other.

# Results

# Discussion

# Conclusion

# Additional Resources
## Video Recording of Performed Demos
[![Video Title](http://img.youtube.com/vi/yTdDMxCpavI/0.jpg)](http://www.youtube.com/watch?v=yTdDMxCpavI "Spatial Partitioning Demo with various Trees and Depths | Octree, K-D Tree, & BSP Tree.")

## Download & Source 
[Build & Results](https://github.com/SlaggyWolfie/slaggy-engine/releases/tag/sp-v0.2)

[Source](https://github.com/SlaggyWolfie/slaggy-engine/tree/sp-v0.2)

# Additional References
