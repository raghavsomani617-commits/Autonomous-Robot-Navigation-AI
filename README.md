# Autonomous Robot Navigation AI

An AI-based autonomous robot navigation project implementing and comparing **BFS, Dijkstra's Algorithm, and A\*** for intelligent pathfinding with dynamic obstacle avoidance.

## Features
- Multiple pathfinding algorithm implementations.
- Algorithm performance comparison.
- Dynamic obstacle avoidance.
- Execution time and navigation performance analysis.
- Experimental reports and visualizations.

## Project Structure
- `Autonomous_Robot_Navigation_AI.ipynb` – Main project notebook.
- `reports/` – Performance reports, datasets, and visualizations.

## Algorithms
- Breadth-First Search (BFS)
- Dijkstra's Algorithm
- A* Search

## Project Objective
To explore efficient autonomous robot navigation through intelligent path planning, obstacle avoidance, and algorithm performance evaluation.
## Performance Analysis

### Average Execution Time
![Average Execution Time](reports/average_execution_time.png)

### Median Execution Time
![Median Execution Time](reports/median_execution_time.png)
## Robustness Analysis

### Obstacle Density vs Path Length
![Obstacle Density Path Length](reports/obstacle_density_path_length.png)

### Obstacle Density Stress Test

[View Stress Test Data](reports/obstacle_density_stress_test.csv)

### Obstacle Density Success Rate

![Obstacle Density Success Rate](reports/obstacle_density_success_rate.png)



## Key Findings & Results

- Implemented and compared three pathfinding algorithms: BFS, Dijkstra's Algorithm, and A* Search.
- Evaluated algorithm performance using execution time measurements.
- Conducted obstacle density experiments to evaluate navigation robustness.
- Navigation success rate decreased as obstacle density increased.
- The recorded success rate was 100% at 20% obstacle density, 40% at 30%, and 0% at 40% and 50%.

### Conclusion

The project demonstrates algorithm-based autonomous pathfinding and evaluates its performance under different obstacle density conditions. The experiments highlight the challenges of reliable navigation in increasingly cluttered environments.

## Author
**Raghav Somani**

B.Tech – Robotics and Artificial Intelligence

---

*Developed as an academic project exploring AI-driven autonomous navigation.*
