# Agent-Based Traffic Simulation on Real Urban Road Networks

A cellular-automaton traffic simulation on real OpenStreetMap road networks using the Nagel–Schreckenberg (NaSch) model, exploring emergent congestion, bottlenecks, and traffic flow across Berlin and San Francisco.

## Overview

This project simulates individual vehicles navigating real urban road networks using an agent-based approach. Road networks are extracted from OpenStreetMap, vehicles are assigned origin–destination pairs and shortest-time routes, and traffic dynamics emerge through cell-based movement rules rather than predefined congestion points.

The simulation adapts the **Nagel–Schreckenberg cellular automaton** to a graph-based urban road network, incorporating speed limits, vehicle spacing, random braking, and edge-level movement.

## Model

- **Real-world road networks:** Extracts drivable street graphs from OpenStreetMap using OSMnx, preserving road geometry and directional structure.
- **Travel-time routing:** Assigns edge travel times based on road lengths and speed limits and routes vehicles using Dijkstra's algorithm.
- **Cellular-automaton dynamics:** Discretizes road segments into approximately 7.5-meter cells and applies the Nagel–Schreckenberg rules at discrete time steps.
- **Emergent congestion:** Models acceleration, collision avoidance, random braking, and road transitions, allowing stop-and-go traffic patterns to emerge.
- **Congestion visualization:** Generates map-based traffic visualizations using rolling speed measurements, color-coded congestion levels, and road-width encoding.
- **Bottleneck analysis:** Identifies congested road segments and explores how network structure, edge betweenness, road capacity, and local clustering relate to congestion.

## Model Dynamics

Each simulation step applies four rules to vehicles on each road segment:

1. **Acceleration:** Vehicles accelerate when their velocity is below the speed limit and the gap ahead permits.
2. **Slowing:** Vehicles reduce their speed to avoid approaching vehicles.
3. **Random braking:** Vehicles randomly decelerate with probability *p*, introducing fluctuations that can generate stop-and-go waves.
4. **Movement:** Vehicles advance along the road according to their updated velocity.

Road transitions are constrained by available space on the next segment, allowing congestion to propagate through the network.

## Visualizations

The simulation generates Google-Maps-style traffic maps where:

- **Color** represents congestion levels based on the speed ratio.
- **Line width** reflects road characteristics and maximum velocity.
- **Annotations** highlight the most congested road segments.

Simulations are explored across Berlin and San Francisco, including different network sizes.

## Network Analysis

The project investigates congestion as a function of both network structure and physical road constraints. It explores:

- Edge betweenness centrality as a measure of route concentration.
- Road capacity approximated by the number of cells per edge.
- Local clustering as an indicator of alternative routes.

A composite congestion-risk score is explored to combine demand, capacity, and route redundancy.

## Technologies

- Python
- NumPy
- NetworkX
- OSMnx
- Matplotlib

## Running the Simulation

1. Install the required libraries.
2. Open the Jupyter notebook.
3. Run the cells to load the road network, initialize vehicles, execute the simulation, and generate congestion visualizations.

Road networks are retrieved from OpenStreetMap, so an internet connection is required.

---

*Course project for CS166: Modeling and Analysis of Complex Systems, Minerva University.*
