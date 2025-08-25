# ARM Cortex M0+ Assembly: Bubble Sort Performance Analysis

This project involves the implementation of the **Bubble Sort algorithm in ARM Cortex M0+ assembly language** to evaluate its performance characteristics concerning varying array sizes. The assignment focuses on leveraging the System Tick Timer to precisely measure the execution time of the sorting algorithm.

## Purpose of the Project

The primary objectives of this project are to:

*   **Assembly Language Proficiency:** Develop and practice writing ARM Cortex M0+ assembly code, understanding its instruction set and memory management.
*   **Timer Interrupt Implementation:** Set up and utilize the System Tick Timer to generate precise time-based interrupts, which are essential for accurate performance measurement.
*   **Performance Evaluation:** Implement the Bubble Sort algorithm in assembly and systematically measure its execution time for different array sizes, thereby analyzing its performance scalability.
*   **Microcontroller Interaction:** Gain practical experience in configuring and interacting with microcontroller peripherals, specifically the System Tick Timer, to extract running time information in microseconds.
*   **Algorithmic Understanding:** Reinforce the understanding of the Bubble Sort algorithm's mechanics at a low-level, observing its behavior and computational cost directly on a microprocessor.

## Project Structure

The project follows a structured approach for performance analysis:

1.  **System Tick Timer Setup:** The System Tick Timer is initialized to generate interrupts, providing the basis for accurate time measurement.
2.  **Iterative Performance Measurement:** The program iteratively applies Bubble Sort to increasing array sizes, measuring and storing each execution time using the SysTick Timer.
3.  **Result Storage and Finalization:** Upon completion, the sorted array's address is saved to `R0`, the execution times array's address to `R1`, and both arrays are stored in memory before the program halts.