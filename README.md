# LMR-H²: Hardware-Accelerated Language-Mediated Robotics with Hierarchical Reasoning

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)![License](https://img.shields.io/badge/license-MIT-blue)![Platform](https://img.shields.io/badge/platform-FPGA%20|%20ARM-orange)![Version](https://img.shields.io/badge/version-1.0.0-informational)

This repository contains the source code, hardware designs, and experimental data for the **LMR-H² (Language-Mediated Robotics with Hardware-accelerated Hierarchical reasoning)** project. LMR-H² is a novel architecture for edge-native, language-guided robotics that eliminates cloud dependencies while providing real-time performance guarantees.

Our system enables robots to understand and execute natural language commands with low latency and high power efficiency, making it suitable for deployment in environments where network connectivity is unavailable, unreliable, or undesirable.

## Table of Contents

- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Performance Highlights](#-performance-highlights)
- [Hardware & Software](#-hardware--software)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Build Instructions](#build-instructions)
- [Running Experiments](#-running-experiments)
- [Citation](#-citation)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)

## Key Features

- **Custom FPGA-based LLM Acceleration**: A specialized FPGA architecture for accelerating quantized (INT4) transformer models, achieving sub-100ms language understanding.
- **Hierarchical Reasoning Module (HRM)**: A multi-layer reasoning system that bridges the gap between high-level language understanding and low-level motor control with real-time planning.
- **Complete Edge-Native Operation**: Eliminates dependencies on cloud services, ensuring privacy, security, and operational reliability in disconnected environments.
- **Real-Time Performance Guarantees**: Deterministic timing on the FPGA and real-time scheduling in the HRM provide worst-case execution time (WCET) bounds suitable for safety-critical applications.
- **Exceptional Power Efficiency**: The entire system operates within an average power budget of 15W, enabling deployment on mobile, battery-powered robotic platforms.

## System Architecture

The LMR-H² system is built on a three-layer hierarchical architecture that separates concerns from high-level language processing to low-level motor execution.

1.  **Linguistic Cortex (Layer 1 - FPGA)**
    -   **Hardware**: Xilinx Kintex UltraScale+ KU15P FPGA
    -   **Function**: Implements a custom, pipelined hardware accelerator for quantized LLM inference (TinyLLaMA, Phi-2). It handles tokenization, transformer computation, and output generation with deterministic latency.

2.  **Hierarchical Reasoning Module (Layer 2 - ARM)**
    -   **Hardware**: ARM Cortex-A78 SoC
    -   **Function**: Translates the natural language output from the Linguistic Cortex into executable plans. It performs semantic parsing, task decomposition (using HTNs), and motion planning (using RRT*).

3.  **Sensorimotor Execution (Layer 3 - Real-Time Control)**
    -   **Hardware**: Distributed motor controllers and sensors
    -   **Function**: Manages real-time sensor fusion (Kalman filters) and executes motor commands at a high frequency (1kHz control loops) with robust safety monitoring.

Here’s a cleanly rewritten version of your text with improved clarity, formatting, and flow while preserving the meaning and structure:

---

## 1. High-Level System Overview

This diagram is ideal for the **top of your README** or a **presentation slide**.
It highlights the three primary layers and the main flow of information.

```mermaid
graph TD
    subgraph User_Input
        A["Natural Language Command"]
    end

    subgraph LMR_H2_Edge_System
        subgraph Layer1_Linguistic_Cortex
            B["FPGA LLM Accelerator (INT4 Quantized Inference)"]
        end

        subgraph Layer2_Hierarchical_Reasoning
            C["HRM: Planner & Decomposer (Symbolic & Motion Planning)"]
        end

        subgraph Layer3_Sensorimotor_Execution
            D["Real-Time Controllers (1kHz Control Loops)"]
        end
    end

    subgraph Robotic_Platform
        E["Actuators & Sensors"]
    end

    A -- "Instruction" --> B
    B -- "LLM Response (Text)" --> C
    C -- "Motor Primitives (Trajectories)" --> D
    D -- "Low-Level Commands" --> E
    E -- "Sensor Data (Vision, State)" --> C
    E -- "Feedback" --> D
```

---

## 2. Detailed System Architecture

This diagram shows the **complete breakdown** of components in each layer (as described in your paper).
Best suited for technical documentation or a dedicated “Architecture” section.

```mermaid
graph LR
    subgraph LMR_H2_System
        %% Layer 1: Linguistic Cortex (FPGA)
        subgraph LAYER1_Linguistic_Cortex
            direction TB
            FPGA_IN["Natural Language (Text)"] --> TKN["Hardware BPE Tokenizer"]
            TKN --> EMB["Embedding Lookup (HBM2 Memory)"]
            EMB --> TF_LAYERS["Pipelined Transformer Layers"]
            TF_LAYERS --> SAMPLER["Hardware Sampler (Top-k, Nucleus)"]
            SAMPLER --> DETKN["Detokenizer"] --> FPGA_OUT["LLM Response (Text)"]

            subgraph Transformer_Layer_Detail
                direction LR
                SYSTOLIC["Systolic Arrays (32x32 INT4 MatMul)"]
                ATTN_ENG["Parallel Attention Engine (Custom Softmax Approx.)"]
                BRAM["Block RAM Caches"]
            end
            TF_LAYERS -.-> SYSTOLIC
            TF_LAYERS -.-> ATTN_ENG
            TF_LAYERS -.-> BRAM
        end

        %% Layer 2: Hierarchical Reasoning Module (ARM SoC)
        subgraph LAYER2_Hierarchical_Reasoning
            direction TB
            HRM_IN["LLM Response"] --> SYM_LAYER["Symbolic Layer"]
            SYM_LAYER -- "Symbolic Plan (PDDL-like)" --> PLAN_LAYER["Planning Layer"]
            PLAN_LAYER -- "Motor Primitives" --> EXEC_LAYER["Execution Layer"]
            EXEC_LAYER -- "Geometric Trajectories" --> HRM_OUT["To Motor Controllers"]

            subgraph HRM_Submodules
              direction TB
              SEMANTIC["Semantic Parser"] --> GROUND["Symbol Grounding"]
              HTN["Hierarchical Task Planner (STRIPS)"]
              MOTION["Motion Planner (RRT*, PRM)"] --> CACHE["Plan Caching"]
            end
            
            SYM_LAYER --> SEMANTIC
            SYM_LAYER --> GROUND
            PLAN_LAYER --> HTN
            EXEC_LAYER --> MOTION
            EXEC_LAYER --> CACHE
        end

        %% Layer 3: Sensorimotor Execution
        subgraph LAYER3_Sensorimotor_Execution
            direction TB
            SENSORS["Sensors - RGB-D Cameras, IMU, F/T, LiDAR"] --> FUSION["Sensor Fusion (Extended Kalman Filter)"]
            FUSION -- "World State" --> SENSOR_OUT["To HRM"]
            
            MOTOR_IN["From HRM"] --> MOTOR_CTRL["Motor Controllers (1kHz PID Loops)"]
            MOTOR_CTRL --> ACTUATORS["Actuators (Joints, Gripper)"]

            SAFETY["Hardware Safety Monitor (E-Stop, Watchdogs)"] -.-> MOTOR_CTRL
        end
    end

    %% Connections
    FPGA_OUT -- "PCIe Gen4" --> HRM_IN
    HRM_OUT -- "CAN-FD Bus" --> MOTOR_IN
    SENSOR_OUT -- "DDS / ROS 2" --> PLAN_LAYER
    SENSOR_OUT -- "DDS / ROS 2" --> EXEC_LAYER

    style FPGA_OUT fill:#f9f,stroke:#333,stroke-width:2px
    style HRM_IN fill:#f9f,stroke:#333,stroke-width:2px
    style HRM_OUT fill:#ccf,stroke:#333,stroke-width:2px
    style MOTOR_IN fill:#ccf,stroke:#333,stroke-width:2px
    style SENSOR_OUT fill:#cfc,stroke:#333,stroke-width:2px
```

---

## 3. End-to-End Data Flow Diagram

This sequence diagram focuses on the **step-by-step flow of data** — from user command to physical robot action.

```mermaid
sequenceDiagram
    participant User
    participant LinguisticCortex as Linguistic Cortex (FPGA)
    participant HierarchicalReasoner as HRM (ARM SoC)
    participant RobotPlatform as Sensorimotor Platform

    User->>LinguisticCortex: "Pick up the red block"
    activate LinguisticCortex
    Note over LinguisticCortex: Hardware-accelerated inference (<100ms)
    LinguisticCortex->>HierarchicalReasoner: LLM Response: "action:pick, object:red_block"
    deactivate LinguisticCortex

    activate HierarchicalReasoner
    Note over HierarchicalReasoner: 1. Semantic Parsing & Grounding
    HierarchicalReasoner->>HierarchicalReasoner: Creates Symbolic Plan: (clear ?o), (grasp ?o)
    Note over HierarchicalReasoner: 2. Task & Motion Planning (HTN, RRT*)
    HierarchicalReasoner->>HierarchicalReasoner: Generates geometric trajectory for arm
    
    HierarchicalReasoner->>RobotPlatform: Motor Commands: [joint_angles, velocity]
    deactivate HierarchicalReasoner
    
    activate RobotPlatform
    Note over RobotPlatform: 1kHz real-time control loop
    RobotPlatform->>RobotPlatform: Executes trajectory
    Note over RobotPlatform: Robot arm moves to red block and grasps it
    RobotPlatform-->>HierarchicalReasoner: Feedback: (Task Succeeded)
    deactivate RobotPlatform
```

---

## Performance Highlights

Our extensive evaluation demonstrates significant improvements over traditional cloud-based and GPU-based edge solutions.

| Metric                     | LMR-H² (FPGA)         | GPU Edge (RTX 4090)  | Cloud (GPT-4)          |
| -------------------------- | --------------------- | -------------------- | ---------------------- |
| **Language Response Time** | **89ms ± 12ms**       | 156ms ± 45ms         | 847ms ± 312ms          |
| **Average System Power**   | **14.3W**             | 285W                 | 45W (Client-side)      |
| **Energy per Task (Wh)**   | **0.097 Wh**          | 1.750 Wh             | 0.361 Wh               |
| **Pick-and-Place Success** | 87.5%                 | 89.2%                | 91.3%                  |
| **Real-Time Guarantees**   | **Yes (Deterministic)** | No (Variable)        | No (Network-dependent) |

## Hardware & Software

### Hardware
- **Compute**: LMR-H² module featuring a Xilinx Kintex UltraScale+ KU15P FPGA and an ARM Cortex-A78 SoC.
- **Robotic Platforms**:
  - **Manipulation**: 6-DOF Franka Emika Panda arm
  - **Navigation**: Custom differential drive robot
- **Sensors**: RGB-D Cameras, LiDAR, IMU, Force/Torque Sensors, Encoders.

### Software
- **FPGA Design**: VHDL/Verilog using Xilinx Vivado Design Suite.
- **HRM & Control**: C++ (17/20) with real-time extensions.
- **Integration**: ROS 2 (Foxy/Galactic) with DDS for middleware.
- **Models**: Quantized TinyLLaMA-1.1B and Phi-2-2.7B.

## Repository Structure

```
LMR-H2/
├── fpga/                  # VHDL/Verilog source for the Linguistic Cortex
│   ├── hdl/               # Core HDL modules (systolic arrays, attention engine)
│   ├── ip_repo/           # Custom IP cores for Vivado
│   └── constraints/       # Timing and physical constraints
├── hrm/                   # C++ source for the Hierarchical Reasoning Module
│   ├── src/               # Implementation files (.cpp)
│   └── include/           # Header files (.h)
├── ros2_ws/               # ROS 2 workspace for system integration
│   └── src/               # ROS 2 packages for sensor drivers and communication
├── benchmarks/            # Scripts and data for running experiments
│   ├── manipulation/      # Pick-and-place, tool-use task scripts
│   └── navigation/        # Goal-directed navigation task scripts
├── docs/                  # Documentation and the research paper PDF
│   └── LMR-H2_Paper.pdf
├── third_party/           # External libraries and submodules
└── README.md              # This file
```

## Getting Started

### Prerequisites
- **Hardware**: LMR-H² development board, a supported robotic platform (Franka Panda or equivalent).
- **Software**:
  - Xilinx Vivado / Vitis 2022.2 or later
  - C++17 compliant compiler (GCC 9+)
  - ROS 2 Foxy Fitzroy or Galactic Geochelone
  - CMake 3.16+

### Build Instructions

1.  **Synthesize the FPGA Bitstream:**
    ```bash
    cd fpga/
    # Follow project-specific scripts to generate the bitstream using Vivado
    make bitstream
    ```

2.  **Compile the Hierarchical Reasoning Module:**
    ```bash
    cd ../hrm/
    mkdir build && cd build
    cmake ..
    make
    ```

3.  **Build the ROS 2 Workspace:**
    ```bash
    cd ../ros2_ws/
    colcon build
    ```

## Running Experiments

To replicate the experiments from our paper, use the scripts provided in the `benchmarks/` directory. Ensure the hardware is set up and all software modules are running.

**Example: Running the Pick-and-Place Benchmark**
1.  Source the ROS 2 workspace: `source ros2_ws/install/setup.bash`
2.  Launch the core LMR-H² system: `ros2 launch lmr_bringup lmr_h2.launch.py`
3.  Execute the benchmark script:
    ```bash
    cd benchmarks/manipulation/
    python3 run_pick_and_place.py --trials 200
    ```

## Citation

If you use this work in your research, please cite our paper:

```bibtex
@article{LMR-H2-2025,
  author    = {[Author Names]},
  title     = {{LMR-H²: Hardware-Accelerated Language-Mediated Robotics with Hierarchical Reasoning}},
  journal   = {To be published},
  year      = {2025},
  note      = {https://github.com/your-repo/LMR-H2}
}
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Acknowledgments

We thank our collaborators, funding agencies, and institutions for their support. This work was supported by [Funding Sources]. We acknowledge the contributions of [Specific Individuals] and thank [Institutions] for providing computational resources and experimental facilities.