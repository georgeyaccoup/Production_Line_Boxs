
# Production_Line_Boxs

Production_Line_Boxs is a simulation / implementation of a two-line production system. In this setup:

- One conveyor (or line) carries the **main product**.
- A second conveyor carries **empty boxes**.
- A **robotic arm** (or equivalent mechanism) picks the main product from its line and places it into the box from the other line.

This project includes PLC logic, configuration files, and templates (e.g. for FactoryIO / Siemens S7) to model, simulate, or deploy the system.

---

## Table of Contents

1. [Features](#features)  
2. [Architecture / Components](#architecture--components)  
3. [Getting Started](#getting-started)  
4. [Usage / Operation](#usage--operation)  
5. [Project Structure](#project-structure)  
6. [Dependencies / Requirements](#dependencies--requirements)  
7. [Contributing](#contributing)  
8. [License](#license)  

---

## Features

- Dual conveyor lines: product line + box line  
- Robotic picking and placing from product → box  
- PLC code / logic for automation  
- Template files for simulation (e.g. FactoryIO / S7)  
- Logging / diagnostics (if supported)  

---

## Architecture / Components

Here are some of the key components you’ll find (or may expect to add) in this project:

| Component | Purpose |
|-----------|---------|
| PLC logic / ladder code | Core automation logic handling sensors, actuators, timing, pickups, safety interlocks |
| Simulation template (FactoryIO, etc.) | Virtual environment to test your system |
| Configuration files | Settings for conveyor speed, sensor thresholds, timing constants |
| Logs / diagnostics | Output for runtime monitoring, debugging |
| Supporting scripts / tools | For testing, initialization, or data export |

---

## Getting Started

These instructions will get you a copy of the project up and running on your local machine / simulation environment.

### Prerequisites

You may need:

- PLC development environment (e.g. Siemens TIA Portal, or whatever PLC platform used)  
- FactoryIO (or compatible simulation tool)  
- A runtime / emulator for the PLC (if not using a physical PLC)  
- A machine/PC capable of running the simulation  

### Installation / Setup

1. **Clone the repository**  
   ```bash
   git clone https://github.com/georgeyaccoup/Production_Line_Boxs.git
   cd Production_Line_Boxs

2. **Open the simulation template**
   Launch the FactoryIO template (if provided) — e.g. `FactoryIO_Template_S7-1200_V16_V16.ap16`

3. **Open PLC project**
   Load the PLC project (in TIA Portal or your PLC IDE) corresponding to the simulation.

4. **Configure I/O mapping**
   Ensure sensor and actuator tags in the PLC match what the simulation expects.

5. **Run / Start the system**

   * Start the simulation
   * Then start the PLC runtime
   * Check logs, sensors, and ensure the robotic arm moves and transfers correctly

---

## Usage / Operation

* Products travel on the product conveyor; boxes travel on the box conveyor.
* When a product arrives at the pickup location and a box is aligned, the robotic arm picks up the product and places it into the box.
* After packing, the box continues its path, and the product line continues feeding new items.
* Safety interlocks (e.g. no box present, no product present) should prevent erroneous movements.

You may want to add:

* Error handling (e.g. if the arm fails or drop occurs)
* Pause / resume logic
* Speed adjustment / synchronization between lines

---

## Project Structure

Here’s a rough layout of the repository:

```
/
├── AdditionalFiles/
│   └── PLCM/             # Supporting PLC modules or libraries
├── IM/
├── Logs/                 # Runtime or simulation logs
├── System/
├── Vci/
├── XRef/
├── FactoryIO_Template_S7-1200_V16_V16.ap16   # Simulation template file
├── FactoryIO_Template_S7-1200_V16_V16.info
└── README.md
```

You may reorganize modules into folders like `src/`, `plc/`, `sim/`, `docs/`, etc. as your project grows.

---

## Dependencies / Requirements

* PLC development software (Siemens TIA Portal or equivalent)
* FactoryIO or compatible simulation engine
* (Optional) Additional libraries or modules used inside your PLC code
* Compatible hardware or emulator if using actual PLC devices

---

## Contributing

Contributions are welcome! If you find bugs, need new features, or have improvements, feel free to:

1. Fork this repo
2. Create a new branch (e.g. `feature/xyz`)
3. Make your changes and commit with descriptive messages
4. Submit a pull request



If you like, I can generate a more detailed README customized with specifics (I/O addresses, PLC variables, screenshots) if you provide those details. Do you want me to produce that next?
