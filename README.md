# Custom MPU6050 IMU Breakout Board

> ✅ **Completed.** Design finalized.

A custom breakout board for the **InvenSense/TDK MPU6050** 6 axis motion sensor, with improved mounting hole clearance to prevent assembly damage. This board was designed as a course improvement task assigned by the lab technical officer for **UNSW MTRN3100**, completed after I had taken the course.

---

## Overview

The MPU6050 is a popular **6 axis inertial measurement unit (IMU)** combining a 3 axis gyroscope and a 3 axis accelerometer in a single package, communicating over I²C. It is widely used in robotics, drones, motion tracking, and orientation sensing projects.

This board was designed as an improved replacement for the MPU6050 breakout used in the **UNSW MTRN3100 (Mechatronics)** course, keeping the proven sensor feature set while fixing a recurring mechanical problem. It was produced as part of a course improvement effort requested by the lab technical officer, carried out after I had completed the course myself.

## Design Improvement

On the previous board used in the course, the mounting holes sat too close to nearby components. When students fastened the board down, the mounting screws clashed with and pressed against the surrounding parts, damaging components during assembly.

This redesign moves the **two top mounting holes, in the top left and top right corners, further out toward the edges**, increasing the clearance between the screw heads and the adjacent components. The result is a robust mount that removes the risk of screw to component damage during installation.

## Key Features

* 🧭 **MPU6050** 6 axis IMU (3 axis gyroscope and 3 axis accelerometer)
* 🔌 **I²C** interface for easy connection to microcontrollers (ESP32, Arduino, and others)
* 📏 **Improved mounting hole clearance**, with top corner holes repositioned to prevent screw and component clash and assembly damage
* 🎓 Designed for the **UNSW MTRN3100** course
* 🧩 Breadboard friendly breakout form factor
* 📐 Designed in EasyEDA

## Schematic

<!-- Add your schematic image here. Put the image file in the /docs folder in this repo,
     then update the path below to match the file name. -->

![Schematic](docs/schematic.png)

*Schematic of the MPU6050 breakout board.*

## 3D View

<!-- Add your 3D render here. Put the image file in the /docs folder in this repo,
     then update the path below to match the file name. -->

![3D View](docs/3d-view.png)

*3D render of the assembled PCB.*

## Project Status

**Completed.** The design has been finalized:

* [x] Schematic capture
* [x] Mounting hole clearance redesign
* [x] PCB layout
* [x] Design review
* [x] 3D render

## About

Designed by **Sina Hafezi Masoomi** as part of my engineering portfolio. Created as a course improvement task assigned by the lab technical officer for UNSW MTRN3100, after I had completed the course.
Feedback and suggestions are welcome!
