# Deadlock Detection and Recovery Toolkit

An interactive web-based toolkit for visualizing deadlock detection and recovery concepts in Operating Systems. The project lets users create processes and resources, assign or request resources, observe Resource Allocation Graph (RAG) and Wait-For Graph (WFG) behavior, and apply recovery techniques when a deadlock is detected.

## Overview

Deadlocks are one of the most important synchronization problems in operating systems. This toolkit provides a simple browser-based simulation that helps students understand how deadlocks form, how they can be detected, and how different recovery strategies affect the system state.

The application uses a live canvas visualization and an input sidebar where users can:

- Add processes and resources.
- Allocate resources to processes.
- Create pending resource requests.
- Detect unsafe/deadlocked states.
- View both RAG and WFG representations.
- Recover using preemption, rollback, or process termination.
- Undo, redo, or reset simulation steps.

## Features

- **Interactive process and resource creation**
  Add custom process IDs such as `P1`, `P2`, and resource IDs such as `R1`, `R2`.

- **Multiple resource instances**
  Each resource can be created with one or more available instances.

- **Resource Allocation Graph visualization**
  The RAG shows processes, resources, allocation edges, and request edges.

- **Wait-For Graph visualization**
  The WFG is generated from current requests and allocations to show process-to-process waiting relationships.

- **Deadlock detection**
  The simulator checks whether processes can complete with the currently available resources. Processes involved in a deadlock are highlighted.

- **Recovery techniques**
  The toolkit supports:
  - Resource preemption
  - Process rollback
  - Process termination

- **Simulation history**
  Undo and redo controls make it easy to step through different scenarios.

- **Live explanation panel**
  Every action updates the explanation area so users can follow what happened in the simulation.

## Tech Stack

- HTML
- CSS
- JavaScript
- Canvas API

No external libraries or frameworks are required.

## Project Structure

```text
Deadlock-Detection-and-Recovery-Toolkit/
+-- index.html    # Main application layout
+-- style.css     # User interface styling
+-- script.js     # Simulation logic, detection, recovery, and drawing
+-- README.md     # Project documentation
```

## How to Run

Because this is a static web project, it can run directly in a browser.

1. Clone or download the repository.

   ```bash
   git clone <repository-url>
   ```

2. Open the project folder.

   ```bash
   cd Deadlock-Detection-and-Recovery-Toolkit
   ```

3. Open `index.html` in any modern browser.

You can also run it with a local development server if preferred:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## How to Use

1. **Add processes**
   Enter a process ID such as `P1` and click **Add**.

2. **Add resources**
   Enter a resource ID such as `R1`, choose the number of instances, and click **Add**.

3. **Assign resources**
   Select a process and a resource, then click **Assign**. This creates an allocation edge from the resource to the process.

4. **Create resource requests**
   Select a process and a resource, then click **Request**. This creates a request edge from the process to the resource.

5. **Observe detection results**
   The state badge shows whether the system is in a **Safe State** or **Deadlock**. Deadlocked processes are highlighted in red.

6. **Apply recovery**
   Choose a process and apply one of the recovery methods:
   - **Preempt Selected Process** releases resources held by the process and lets it wait to reacquire them.
   - **Rollback Selected Process** clears that process's allocations and pending requests.
   - **Kill Selected Process** removes the process and releases its resources.

7. **Use history controls**
   Use **Undo**, **Redo**, and **Reset** to explore different simulation paths.

## Example Deadlock Scenario

Try this simple example:

1. Add processes `P1` and `P2`.
2. Add resources `R1` and `R2`, each with `1` instance.
3. Assign `R1` to `P1`.
4. Assign `R2` to `P2`.
5. Make `P1` request `R2`.
6. Make `P2` request `R1`.

The toolkit should detect a deadlock because each process is holding one resource while waiting for the other.

## Detection Logic

The application builds allocation and request data from the current simulation state. It calculates available resources, checks which processes can finish, and marks processes that cannot complete while holding and waiting for resources.

The WFG is derived from the RAG:

- If process `P1` requests a resource currently held by `P2`, the WFG contains an edge from `P1` to `P2`.
- Cyclic waiting relationships represent potential deadlock conditions.

## Recovery Methods

### Preemption

Preemption releases resources from a selected process. Released resources may be reassigned to waiting processes. The selected process remains in the system and waits to reacquire its resources.

### Rollback

Rollback releases the selected process's resources and removes its pending requests. This represents returning the process to a previous safe checkpoint.

### Process Termination

Termination removes the selected process from the system completely. Its held resources are released and may be reassigned to waiting processes.

## Educational Purpose

This project is designed for learning and demonstration. It is useful for:

- Operating Systems lab assignments
- Classroom demonstrations
- Deadlock detection practice
- Visualizing RAG and WFG behavior
- Comparing recovery strategies

## Limitations

- The simulator is intended for educational scenarios, not production scheduling.
- Input validation is basic.
- State is stored only in browser memory and resets when the page is refreshed.
- The current interface focuses on manual simulation instead of importing predefined test cases.

## Future Improvements

- Export and import simulation scenarios.
- Add automatic example presets.
- Show a detailed detection table with available, allocation, request, and finish values.
- Improve cycle reporting in the Wait-For Graph.
- Add drag-and-drop node positioning.
- Add support for saving simulations in local storage.

## License

This project is open for educational use. Add a license file if you plan to publish or distribute it formally.
