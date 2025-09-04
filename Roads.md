# Introduction
Roads in the TranSim are very different to those in Cities: Skylines 1 and 2. In this game, roads are generally composed of road nodes and road sections. Road nodes are mid- or end-points of roads, and aren't intersections, roundabouts, U-turns, cul-de-sacs or bays. The intersections, road ends and road segments are road sections. Moreover, each node-end can have only one section connected.

## Road sections
Road sections can be one of three types:
* Road ends - with only one road node. These if added allow vehicles to turn around when they reach end of road.
* Road segments - with two nodes. These pass the majority of traffic. These can also be subdivided into two sub-types:
    * Transition segments - if both roads are different.
    * Simple segments - if both are the same.
* Multinodes - with more than two nodes. These allow vehicles to choose their direction from any road that is allowed by the signage and isn't one-way incoming to the concerned intersection. These also can be divided into three sub-types:
    * Wye sections - they merge or split roads without intersecting. These don't have traffic lights by default.
    * Intersections - these join multiple roads in a space-efficient way. Larger intersections often require traffic lights.
    * Crossings - these cross two incompatible streams of traffic. Examples are road to rail and pedestrian crossings. Very busy crossings might require conversion to flyovers to maintain traffic flow.

## Road nodes
Road nodes are the locations which start or end road sections. They also define the allowed vehicles, traffic layouts, the purpose of the road, and the exact direction and position of each segment. Each node has two ends, of which each can have one section connected. The direction of each end is exactly opposite of the other end on the same node.

## Tools
The roads are built primarily with the **road construction tool**. This tool has many settings and modes to build roads, which also can be expanded with mods, like Anarchy. This article is focused primarily on the capabilities which don't require mods. The "zeroth" click is always the start point. These are all placement modes:
* Straight - places a straight line. It's the simplest mode, but allows only straight lines, like the name implies.
* Two-click ellipse - places an ellipse. The first click sets the direction and the common tangent point of both the beginning and the end. The second click sets the endpoint of the ellipse.
* Three-click spline - the first click sets the starting tangent. The second click sets the endpoint. The third click sets the end tangent and finalizes the road.
* S-bend - the first click sets the starting tangent. The second click sets the endpoint. The third click isn't needed because the starting and end derivatives are the same, and so both tangents are opposite each other.
* Circular arc - each click after the zeroth click creates a new circular arc segment. If the road construction starts without the starting node or its tangent, the first segment will be a straight line.

## How to make roads
To build roads, one needs to have a piece of buildable land and optionally existing road to connect to. To build the roads, first the initial node has to placed by clicking the start position of the road system with any placement mode. Then, the appropriate placement mode has to be picked to start building the road. Each placement mode requires a different strategy and yields different results. They're described above, in the tools section. After placing the last segment with given tool, one needs to right click to cancel placement and choose different tool or stop the construction entirely to focus on other parts of the city.