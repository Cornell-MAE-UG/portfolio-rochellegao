---
layout: project
title: Small-Scale Wind Turbine Blade Design
description: Aerodynamic design, structural analysis, and experimental evaluation of a small-scale wind turbine.
technologies: [MATLAB, CAD Modeling, Wind Tunnel Testing]
image: /assets/images/blade.jpeg
---

## Project Overview

Designed and experimentally evaluated a small-scale, three-bladed wind turbine to maximize average mechanical power output under a prescribed Weibull wind velocity distribution while satisfying geometric, manufacturing, structural, and operational constraints.

## Design Process

Our team developed tapered and nonlinearly twisted NACA 2412 blades designed to operate at 1200 RPM. Aerodynamic principles guided the chord and pitch distributions, while MATLAB-based blade-element modeling and structural analysis were used to evaluate aerodynamic loading and bending stress. The final design had a predicted maximum bending stress of 1.62 MPa, corresponding to a nominal factor of safety of 33.9.

<figure style="text-align: center;">
    <img src="{{ '/assets/images/blade-cad.png' | relative_url }}"
         alt="Final blade CAD model"
         style="width: 65%;">
    <figcaption>Figure 1. Final CAD model of the wind turbine blade.</figcaption>
</figure>

## Experimental Testing and Results

The turbine was evaluated in a wind tunnel at five wind speeds ranging from 4 to 6.5 m/s. We collected 67 measurements to characterize mechanical power output and aerodynamic efficiency under varying brake loads. The maximum recorded power output was 0.661 W at 1854 RPM. Experimental findings suggested that increasing chord length and reconsidering the selected operating speed could improve performance in future design iterations.

<div style="display: flex; flex-wrap: wrap; gap: 20px; justify-content: center;">
    <figure style="flex: 1 1 300px; margin: 0; text-align: center;">
        <img src="{{ '/assets/images/power-vs-rpm.png' | relative_url }}"
             alt="Mechanical power versus rotational speed"
             style="width: 100%;">
        <figcaption>Figure 2. Mechanical power versus rotational speed.</figcaption>
    </figure>
    <figure style="flex: 1 1 300px; margin: 0; text-align: center;">
        <img src="{{ '/assets/images/power-coefficient-vs-tsr.png' | relative_url }}"
             alt="Power coefficient versus tip-speed ratio"
             style="width: 100%;">
        <figcaption>Figure 3. Power coefficient versus tip-speed ratio.</figcaption>
    </figure>
</div>

## My Contribution

I generated airfoil and blade geometry coordinates for CAD integration and modeled the turbine hub. I collaborated with team members on blade geometry development, MATLAB-based structural analysis, and wind tunnel testing. I also analyzed experimental data and generated power versus rotational speed curves to evaluate turbine performance and identify opportunities for design improvement.