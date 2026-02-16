# Parallel Architectures in Cloud Data Centers  
## Case Study: Google Cloud TPU Pods  

### Overview
This coursework project analyzes how Google Cloud TPU pods implement large-scale parallel architectures to support AI workloads. The study connects textbook parallel architecture concepts with real-world cloud infrastructure.

---

## System Architecture

The TPU pod integrates multicore CPUs and TPU accelerators connected through a high-speed 2D torus interconnect.

![TPU Architecture](tpu_architecture.png)

---

## Key Architectural Components

- Multicore CPUs for orchestration
- TPU accelerators for matrix computation
- High-Bandwidth Memory (HBM)
- 2D Torus interconnect topology
- Hierarchical memory system

---

## Architectural Insights

- Heterogeneous computing improves performance per watt
- Specialization reduces training time significantly
- Interconnect topology is critical for scalability
- Energy efficiency is a major design consideration

---

## References

1. Google Cloud TPU System Architecture  
2. Putnam et al., ISCA 2014  
3. Patterson & Hennessy, Computer Organization and Design
