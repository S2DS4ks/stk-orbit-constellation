# STK–MATLAB Orbit and Constellation Simulation

[简体中文](README_CN.md)

Orbital mechanics coursework using STK scenarios and MATLAB automation.

**Technical stack** · STK, MATLAB, COM automation

## System architecture

```mermaid
flowchart LR
    A["Orbit and scenario inputs"]
    B["MATLAB COM automation"]
    C["STK analysis"]
    D["Coverage and maneuver outputs"]
    A --> B --> C --> D
```

## Coverage and transfer scenarios

The MATLAB scripts use STK automation for grid revisit, Walker constellation coverage and maneuver examples. A revisit statistic depends on the analysis interval, grid resolution and access rules. For the transfer example, the velocity difference is taken at a common position and uses a consistent unit system.

$$
v_1=\sqrt{\mu/r_1},\quad v_{t,1}=\sqrt{\mu(2/r_1-1/a_t)},\quad a_t=(r_1+r_2)/2
$$

## Existing results and validation boundary

The archived outputs are scenario simulations. The precise STK setup, propagator and access rules determine repeatability. No new STK replay was performed.

## How to run

The public edition is a technical study. Executing the original workflow requires the original inputs, software and applicable permissions.

## Evidence and provenance

Sources: archived STK and MATLAB course reports and scripts for coverage and transfers.
