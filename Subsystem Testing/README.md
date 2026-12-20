## Overview
The files contained in this subfolder, Subsystem Testing, are several microcontroller test sketches of the subsystems used in the project/product.

The listener unit and the alarm units' sketches were broken down into their core subsystems, and each subsystem was then made into its own test sketch to allow for easier validation of the subsystem behavior.

Each sub-folder and file is named according to the subsystem that is being tested.

### Notes on Comments
Each test sketch has a structured comment block at the top that consists of:
- Test Name
- Purpose
- Method
- Expected Results
- Notes (If any)

These comments serve to provide a high-level understanding of the sketch and what the test is validating and the expected behavior.

Very few inline comments are used within the code itself because these sketches are intended for functional testing and not for a detailed code explanation. The sketches for the full system have much more comprehensive, line-by-line documentation and explanations for those who want to understand the implementation of the code. 

These test sketches are to isolate and validate the subsystems' functionality and behavior, not to break down the system architecture. 

## Subsystem Testing Videos
Below are videos of important subsystem testing and full integration that were performed based on the files located in this sub-folder.

### T3 Pattern Detecion
https://github.com/user-attachments/assets/1e066a59-2c07-4392-9ec7-a8e28cb5691a

### Verification of working DC vibration puck circuit, LED array, with ongoing wireless communication being performed
https://github.com/user-attachments/assets/199268a4-e915-4c5b-8df0-6fd5147815cc

### Full integration of all subsystems including Android Smartphone App
https://github.com/user-attachments/assets/61c9d90b-ccba-435e-84a3-6080dbcab313
