
# AQUASENSE
### Intelligent Water Overflow Prediction System Using Differential Calculus

<p align="center">
  <strong>U23MA102 – Calculus for Engineers</strong><br>
  Nehru Institute of Technology
</p>

---

## 1. Project Overview

AQUASENSE is an interactive mathematical simulation designed to estimate the remaining time required for a water storage tank to reach its maximum capacity.

The project demonstrates the practical application of Differential Calculus by analysing the rate of change of water height over time.

It provides a visual tank model, adjustable simulation parameters, mathematical calculations and a water-height prediction graph.

## 2. Problem Statement

Water storage tanks can overflow when their filling process is not monitored properly.

AQUASENSE addresses this problem through a mathematical prediction model that estimates the time remaining before a tank reaches its maximum water height.

## 3. Objectives

- Apply Differential Calculus to a practical engineering problem.
- Understand the rate of change of water height.
- Calculate estimated filling time.
- Visualize water-level progression.
- Demonstrate the relationship between mathematics and water management.

## 4. Mathematical Foundation

Let:

- `H` = Maximum tank height
- `h₀` = Initial water height
- `r` = Constant filling rate
- `t` = Time

The rate of change of water height is:

`dh/dt = r`

For a constant filling rate:

`h(t) = h₀ + rt`

At maximum capacity:

`H = h₀ + rT`

Therefore, the estimated time to reach maximum capacity is:

`T = (H - h₀) / r`

### Sample Calculation

Given:

- Maximum tank height = 200 cm
- Initial water height = 120 cm
- Filling rate = 4 cm/min

Calculation:

`T = (200 - 120) / 4`

`T = 80 / 4`

**T = 20 minutes**

## 5. Main Features

- Interactive water tank visualization
- Adjustable tank capacity
- Adjustable current water level
- Adjustable water filling rate
- Automatic remaining-time calculation
- Dynamic water-height prediction graph
- Mathematical explanation
- Responsive dashboard interface

## 6. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Interface and visual design |
| JavaScript | Simulation and calculations |
| HTML Canvas | Prediction graph |
| GitHub Pages | Project hosting |

## 7. System Workflow

1. Enter or adjust the maximum tank height.
2. Set the current water level.
3. Set the assumed filling rate.
4. Calculate the remaining filling time.
5. Display the predicted water-level progression.
6. Update the results when simulation parameters change.

## 8. Applications

- Residential water storage
- Industrial water tanks
- Water management studies
- Mathematical engineering simulations
- Foundation for future smart monitoring systems

## 9. Assumptions and Limitations

The current mathematical model assumes:

- A constant positive water filling rate.
- No water leakage or outflow.
- A uniform tank cross-section.
- Accurate input measurements.

This project is an educational simulation. It does not connect to physical sensors or automatically control a water pump.

## 10. Future Enhancements

- Real-time water-level sensor integration.
- Variable filling-rate modelling.
- IoT-based monitoring.
- Alert and notification systems.
- More advanced mathematical prediction models.

## 11. Project Team

**OCTANE DEMONS**

Nehru Institute of Technology  
B.Tech – Information Technology

## 12. Conclusion

AQUASENSE demonstrates how Differential Calculus can be applied to estimate the filling time of a water storage tank.

By connecting the mathematical concept of rate of change with a practical engineering application, the project illustrates the importance of mathematical modelling in everyday problem-solving.

---

**AQUASENSE | Mathematics Applied to Water Intelligence**
