# Low-Cost Two-Dimensional Pen Plotter

An affordable learning platform for CNC fundamentals, developed as a FUSION hackathon project at KPR Institute of Engineering and Technology by team **ERROR 404**.

## Team

- Aarthi J (Team Leader)
- Abisree J S
- Mohamed Sajath R
- Deekshith Kumar A U
- Mukilan V

## About the project

Conventional CNC machines are expensive to buy and maintain, which makes hands-on learning difficult for beginners. This project addresses that barrier with a low-cost two-dimensional pen plotter: instead of a cutting tool, a pen draws on paper, making computer-controlled X–Y motion easy to see and understand.

## Key points

- **Team-reported budget:** under ₹1,000
- **Motion:** coordinated movement along X and Y axes, with a pen-lifting mechanism to separate drawing strokes from non-drawing travel
- **Purpose:** learn CNC fundamentals — coordinates, motion commands, controllers, motor drivers, calibration — without an industrial machine
- **Status:** partially built prototype. The report documents the proposed implementation, planned tests and expected learning outcomes; measured performance results are not yet verified.

## Proposed system

- Arduino Nano-compatible controller
- Two salvaged miniature motion assemblies for X and Y travel
- Two compatible motor-driver channels
- Small hobby servo and pen holder for pen lifting
- Rigid reused base and supports
- Regulated low-voltage power supply
- Wire, fasteners, pen and paper

## How it works

Digital outline → motion commands → controller → motor drivers → X–Y movement → drawing on paper. A separate pen-control signal lifts the pen between strokes.

## Demo

https://github.com/user-attachments/assets/afab67c6-7c73-4f02-8f6f-001eb44dc8de

[Open the video file](pen-plotter-demo.mp4)

## Report

[Read the full project report](project-report.pdf)














