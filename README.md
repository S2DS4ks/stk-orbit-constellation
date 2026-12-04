# STK–MATLAB Orbit and Constellation Simulation

[简体中文](README_CN.md)

**Technical stack** · STK, MATLAB, COM automation

## Project Overview

Orbital mechanics coursework using STK scenarios and MATLAB automation.

## System Architecture

```mermaid
flowchart LR
    A["Orbit and scenario inputs"]
    B["MATLAB COM automation"]
    C["STK analysis"]
    D["Coverage and maneuver outputs"]
    A --> B --> C --> D
```


## Mathematical Modeling

$$
v=\sqrt{\mu(2/r-1/a)}
$$

## Algorithms and Implementation

The inputs are orbital elements and scenario geometry. MATLAB automates grid revisit, Walker coverage and maneuver scenarios through STK interfaces.

## Experimental or Simulation Results

Historical simulation reports cover coverage, links, attitude, perturbations and transfers. Outputs are scenario-dependent.



## Repository Structure

This public edition includes bilingual technical notes and a system diagram. The setup section describes the historical engineering environment and entry points.

## Installation and Usage

MATLAB and the licensed STK version matching the script's COM ProgID. Review Exp15 scripts and Exp16.m before connecting to STK.

## References and Attribution

Exp15_MaxRevisit_Grid.m, Exp15_Walker_Coverage.m, Exp16.m and archived scenario reports.

Course reports include collaborators and third-party handouts. Confirm authorship and inspect each scenario before releasing it.

Redistribution of source artifacts is subject to their respective owners' permission.
